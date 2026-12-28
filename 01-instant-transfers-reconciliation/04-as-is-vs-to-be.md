4. AS-IS vs TO-BE
4.1 AS-IS: how a transfer works today
1.  The customer confirms the transfer and the app calls the core banking API.
2.  The core debits the account immediately and queues the instruction for the next cut-off (10:00, 13:00 or 16:00 on business days).
3.  A batch job builds a payment file and sends it to the clearing system.
4.  The clearing system returns acknowledgement and rejection files, often hours later.
5.  Rejections are reversed by hand, with approval by email.
6.  The next day, analysts download the clearing report and a core extract and match them in spreadsheets.
Symptom	Root cause	Impact (synthetic)
API timeout, customer retries, second debit	No idempotency key and no payment status model	420 duplicates per 100,000 submissions
Transfer shows “pending” for hours	Batch cut-offs and no real-time status	18% of transfer contacts
Rejected payments need manual reversal	Debit at submission, no reservation	Reversal effort, customer left without funds
Breaks found two days later	Spreadsheet matching on date and amount	€2.1M in suspense at month-end
Adjustments approved by email	No maker-checker in the system	Internal Audit finding
Partial audit trail	Status held in three systems	Slow investigations
4.2 TO-BE design principles
1.  Idempotent by design: one customer instruction produces one payment, one reservation and at most one debit.
2.  Reserve, send, confirm, post: money is booked only when a final status is known.
3.  UNKNOWN is a first-class state: no payment is resubmitted or released while its outcome is unknown.
4.  Reconciliation is automated: people handle breaks only, and every financial correction goes through maker-checker.
5.  Controls are system behaviour, not email: the audit trail, segregation of duties and role-based access are enforced in the workflow.
4.3 TO-BE happy path and latency budget
Step	Lane	What happens	Budget (p95)
1	Customer	Reviews the payment and sees the payee-verification result	Outside budget
2	Customer	Confirms with strong authentication bound to amount and payee	Outside budget
3	Channel API	Validates fields and checks the idempotency key	100 ms
4	Risk service	Returns a real-time decision	400 ms
5	Core ledger	Reserves funds atomically (in parallel with step 4)	150 ms
6	Orchestrator	Builds and submits the message to the CSM	150 ms
7	CSM	Routes, settles and returns a final status	6 s
8	Orchestrator	Maps the status and posts the journal in one transaction	300 ms
9	Channel API	Returns the result and sends a push notification	100 ms
Internal processing takes about 1.05 seconds because steps 4 and 5 run in parallel. With 6 seconds for the CSM, roughly 2.9 seconds remain as contingency inside the 10-second limit.
Status model: CREATED → RESERVED → SUBMITTED → ACCEPTED, REJECTED or UNKNOWN. UNKNOWN resolves to ACCEPTED or REJECTED, or moves to the Exceptions queue. A final status never moves backwards.
4.4 Money movement: the ledger view
Accounts (synthetic): 2010 customer current accounts (liability); 1120 CSM settlement account (asset, the bank’s pre-funded position); 1990 payments suspense (asset-type clearing account for unexplained items).
Event	Customer account 2010	CSM settlement 1120	Suspense 1990	Control
1. Checks pass	Hold placed on available balance, no posting	None	None	Idempotency key stored with the hold
2a. Final status ACCEPTED	DR amount	CR amount	None	One journal per payment, written in the same transaction as the status change
2b. Final status REJECTED	Hold released	None	None	Customer sees the mapped reason
2c. No answer in 10 s (UNKNOWN)	Hold stays	None	None	Status inquiry first, never a blind resubmission
3. Recon finds CSM settled, bank UNKNOWN, hold still held (B5)	DR amount once confirmed	CR amount	None	Maker proposes, checker approves, reason code recorded
4. Recon finds CSM settled, no hold or payment record (B2, or B5 with the hold released)	DR when the customer is debited	CR amount	DR amount now, CR when cleared	Maker-checker. Options: debit the customer, recall the payment, or write off with Finance Controller approval
5. Recall accepted by the beneficiary bank	CR amount	DR amount	None	New journal linked to the original payment
Every journal balances (debits equal credits). Query Q5 in section 10 checks this daily.
Break types used throughout: B1 missing at CSM; B2 missing at bank; B3 amount mismatch; B4 duplicate at CSM; B5 status mismatch (CSM settled, bank shows UNKNOWN or REJECTED); B6 timing difference that clears in the next cycle.
4.5 Process maps (swimlanes)
The maps are Mermaid source, so they render on GitHub and in Notion as well as here. Solid arrows are the main path and the labels name the exceptions.
AS-IS: batch transfer, with the duplicate-debit and manual-reconciliation edge cases
flowchart LR
  subgraph CUS[Customer]
    C1([Confirms transfer])
    C2([Sees error and taps again])
    C3([Calls, debited twice])
  end
  subgraph API[App and API]
    A1[Basic validation]
    A2{API times out}
  end
  subgraph COR[Core banking]
    K1[Debit account immediately]
    K2[Queue for next cut-off]
  end
  subgraph CLR[Batch and clearing]
    B1[Build payment file at 10:00, 13:00 or 16:00]
    B2[Send file to clearing]
    B3[Return acknowledgement or rejection file, hours later]
  end
  subgraph OPS[Operations]
    O1[Reverse rejected payments by hand, email approval]
    O2[Next day, match clearing report to core extract in spreadsheets]
    O3[Chase breaks by email and adjust suspense]
  end
  C1 --> A1 --> K1
  K1 --> K2 --> B1 --> B2 --> B3
  K1 --> A2
  A2 -- yes --> C2
  C2 -- second debit --> A1
  A2 -- no --> K2
  C2 -.-> C3
  C3 --> O1
  B3 -- rejected --> O1
  B3 --> O2 --> O3
A timeout after the debit makes the customer retry, and the retry debits again. Rejections and breaks surface only through hand work the next day.
TO-BE 1: initiation, duplicate guards, risk decision and reservation
flowchart TD
  subgraph CUS[Customer]
    C1([Reviews payment and payee check result])
    C2([Confirms with strong authentication])
    C3([Confirms near-duplicate warning])
    C4([Sees decline or neutral message])
  end
  subgraph API[Channel API]
    A1[Validate fields, amount and IBAN checksum]
    A2{Idempotency key seen before}
    A3[Return the original response]
    A4[Reject with PAY-4091]
    A5{Same payee, amount and reference in last 120 s}
  end
  subgraph ORC[Orchestrator]
    P1[Start risk decision and reservation in parallel]
    J1[Both approved and reserved]
    O1([Submit to the CSM])
  end
  subgraph RSK[Risk service]
    R1{Real-time decision}
  end
  subgraph LED[Core ledger]
    L1{Reserve funds and check limits}
  end
  C1 --> C2 --> A1
  A1 -- invalid --> C4
  A1 -- valid --> A2
  A2 -- same payload --> A3
  A2 -- different payload --> A4
  A2 -- new key --> A5
  A5 -- no --> P1
  A5 -- yes --> C3 --> P1
  P1 --> R1
  P1 --> L1
  R1 -- approve --> J1
  R1 -- step-up --> C2
  R1 -- route to standard or reject --> C4
  L1 -- reserved --> J1
  L1 -- insufficient funds or limit --> C4
  J1 --> O1
Idempotency and near-duplicate checks run before any money is touched. The risk decision and the reservation run in parallel, and only both together release the payment to the CSM.
TO-BE 2: submission, final status and the UNKNOWN loop
flowchart TD
  subgraph ORC[Orchestrator]
    S1[Build message and start the 10 second timer]
    S2{Final status within 10 s}
    S3[Mark ACCEPTED]
    S4[Mark REJECTED and map the reason code]
    S5[Mark UNKNOWN, keep the hold, never resubmit]
    S6[Send status inquiries at 15 s, 60 s and 5 min]
    S7{Final status found}
  end
  subgraph CSM[Clearing and settlement mechanism]
    M1[Route and settle]
  end
  subgraph LED[Core ledger]
    L1[Post journal DR 2010 CR 1120 and consume the hold]
    L2[Release the hold, no posting]
  end
  subgraph CUS[Customer]
    C1([Sent notification])
    C2([Declined with mapped reason])
    C3([We are confirming your payment, please do not resend])
  end
  subgraph OPS[Operations]
    O1[Exceptions queue, high severity]
    O2[Maker proposes resolution with reason code]
    O3{Checker approves, must differ from maker}
    O4[Post approved correction and close]
  end
  S1 --> M1 --> S2
  S2 -- accepted --> S3 --> L1 --> C1
  S2 -- rejected --> S4 --> L2 --> C2
  S2 -- no answer --> S5
  S5 --> C3
  S5 --> S6 --> S7
  S7 -- accepted --> S3
  S7 -- rejected --> S4
  S7 -- still unknown --> O1 --> O2 --> O3
  O3 -- approved --> O4
  O3 -- returned --> O2
Silence from the CSM is never treated as failure. The hold stays, the payment is never resubmitted, and a person resolves it under maker-checker only after the inquiries run out.
TO-BE 3: reconciliation, break handling and daily close
flowchart TD
  subgraph SYS[Reconciliation engine]
    R1[Load bank payments and CSM settlement records]
    R2[Match on E2E id, amount and currency]
    R3{Break found}
    R4[Classify break B1 to B6]
    R5{Timing difference}
    R6[Auto-close when matched next cycle]
    R7[Create break and start ageing timer]
  end
  subgraph OPS[Payments Operations]
    P1[Assign within 1 hour]
    P2[Investigate with evidence from both sides]
    P3[Maker proposes resolution and reason code]
  end
  subgraph CHK[Approval]
    K1{Checker differs from maker and amount within limit}
    K2[Escalate to Finance Controller]
    K3[Approve]
  end
  subgraph LED[Core ledger]
    G1[Post adjustment linked to payment and break]
  end
  subgraph FIN[Finance]
    F1[Tie out account 1120 to the CSM statement]
    F2{Unexplained difference is zero}
    F3[Sign off the daily close]
    F4[Block sign-off and alert]
  end
  R1 --> R2 --> R3
  R3 -- no --> F1
  R3 -- yes --> R4 --> R5
  R5 -- yes --> R6 --> F1
  R5 -- no --> R7 --> P1 --> P2 --> P3 --> K1
  K1 -- yes --> K3
  K1 -- over limit --> K2 --> K3
  K1 -- same user, blocked with PAY-4101 --> P3
  K3 --> G1 --> F1
  F1 --> F2
  F2 -- yes --> F3
  F2 -- no --> F4
Only timing differences close themselves. Every other break reaches the ledger through a maker, a different checker and a posted adjustment, and the day cannot close while any difference is unexplained.
Status model
stateDiagram-v2
  [*] --> CREATED
  CREATED --> RESERVED: checks pass, funds held
  CREATED --> REJECTED: validation or risk decline
  RESERVED --> SUBMITTED: sent to the CSM
  RESERVED --> REJECTED: hold expired or CSM unavailable
  SUBMITTED --> ACCEPTED: final status ACSC
  SUBMITTED --> REJECTED: final status RJCT
  SUBMITTED --> UNKNOWN: no answer in 10 s
  UNKNOWN --> UNKNOWN: inquiries exhausted, moves to Exceptions queue
  UNKNOWN --> ACCEPTED: late confirmation or approved resolution
  UNKNOWN --> REJECTED: late rejection or approved resolution
  ACCEPTED --> [*]
  REJECTED --> [*]
ACCEPTED and REJECTED are final. A recall never changes the original payment; it creates a separate linked return (section 9, US-20).
