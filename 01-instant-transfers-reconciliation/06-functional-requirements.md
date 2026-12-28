6. Functional requirements (FRD excerpt)
6.1 Functional requirement index
ID	Functional requirement	Traces to
FR-01	Instruction validation	BR-02
FR-02	Balance and limit checks	BR-02
FR-03	Idempotency key handling	BR-03
FR-04	Near-duplicate detection	BR-03
FR-05	Authentication bound to amount and payee	BR-04
FR-06	Payee verification handling	BR-04
FR-07	Real-time risk and sanctions decision	BR-06
FR-08	Compliance-safe messaging and reason-code visibility	BR-07
FR-09	Fund reservation, hold expiry and release	BR-02
FR-10	CSM submission, 10-second timer and circuit breaker	BR-01
FR-11	Final-status handling and reason-code mapping	BR-01, BR-02
FR-12	UNKNOWN protocol and late confirmations	BR-05
FR-13	Atomic ledger posting	BR-02
FR-14	Append-only audit events	BR-08
FR-15	Masking, role-based access and retention	BR-08
FR-16	Reconciliation matching and break classification	BR-10
FR-17	Break assignment, ageing and escalation	BR-11
FR-18	Manual adjustment control (maker-checker)	BR-09
FR-19	Daily ledger tie-out and close gate	BR-12
FR-20	Recall request and return processing	BR-13
FR-21	Customer status and notifications	BR-01, BR-05
The specifications below show the level of detail I write for the rules that carry the most risk. Error codes are collected in section 6.4.
6.2 Detailed rules, initiation
FR-01 Instruction validation. Runs before any balance is touched. Failures return HTTP 422 and write a validation event to the audit trail.
Field	Rule	Error
amount	Greater than 0.00, at most 2 decimals, currency EUR	PAY-4006
creditor_iban	Valid country format and mod-97 checksum	PAY-4003
creditor_name	1 to 70 characters, no control characters	PAY-4007
reference	At most 140 characters, from the permitted payment character set	PAY-4008
Idempotency-Key header	Required, UUID v4	PAY-4009
debtor_account_id	Belongs to the authenticated customer and is active	PAY-4010
FR-02 Balance and limit checks.
• Available balance = ledger balance minus active holds minus pending debits. The amount must not exceed it (PAY-4001).
• The daily outbound limit counts ACCEPTED, RESERVED, SUBMITTED and UNKNOWN payments for the customer’s calendar day in CET. The default is €5,000, adjustable by the customer up to the bank maximum. An amount equal to the remaining limit passes; €0.01 more fails with PAY-4002.
• In degraded mode (risk engine unavailable) a per-payment limit of €500 applies. This is a parameter to agree with Fraud.
• The balance check and the reservation are one atomic operation, so two simultaneous payments cannot spend the same balance (F08).
FR-03 Idempotency key handling.
• The key is scoped to the customer. The key and a hash of the request body are stored for 24 hours.
• Same key and same body: return the stored response with the header Idempotent-Replay: true and no side effects.
• Same key and a different body: HTTP 409, PAY-4091, nothing created.
• A second request that arrives while the first is still running waits up to 2 seconds for it, then returns the stored response, or HTTP 202 with the payment id if it is still running.
• The app also disables the confirm button after the first tap, but the server never relies on that.
FR-04 Near-duplicate detection.
• Match key: debtor account, payee IBAN hash, amount and reference, against payments in status RESERVED, SUBMITTED, UNKNOWN or ACCEPTED in the last 120 seconds, or at any age while a payment is still UNKNOWN.
• A match without the flag confirm_possible_duplicate returns HTTP 409, PAY-4092, and creates no reservation.
• A match with the flag proceeds and stores near_duplicate_ack = true, so Query Q3 can tell a confirmed repeat from a control failure.
FR-05 Authentication bound to amount and payee. The authentication token carries a hash of the amount and the payee IBAN and is valid for 5 minutes. A changed amount or payee, or an expired token, returns PAY-4005 and requires a new authentication.
FR-06 Payee verification handling.
Verification result	Customer sees	Rule
MATCH	Confirmation of the payee name	Proceed
CLOSE_MATCH	The suggested name	Customer picks the suggested name or keeps their own. The choice is logged
NO_MATCH	A prominent warning	Proceed only after an explicit acknowledgement stored with the payment, otherwise PAY-4004
UNAVAILABLE	A notice that the payee could not be checked	Proceed with acknowledgement and a lower per-payment limit of €1,000 (parameter to agree with Fraud)
FR-07 Real-time risk and sanctions decision. Budget 400 ms. Inputs: customer, device, amount, payee hash, verification result and recent velocity. Every decision is logged with the rule version.
Decision	System behaviour	Customer sees
APPROVE	Continue to submission	Nothing extra
STEP_UP	New authentication bound to the same amount and payee	An authentication prompt
ROUTE_STANDARD	Not sent instantly. A case is created for Compliance and a standard transfer is offered	Approved neutral wording (FR-08)
REJECT	Declined with no reservation	Approved neutral wording (FR-08)
If the risk engine does not answer within 400 ms, degraded-mode rules apply and the payment is flagged for post-event review (F07).
6.3 Detailed rules, processing, control and reconciliation
FR-08 Compliance-safe messaging. Customer texts for compliance outcomes are stored as approved templates owned and signed off by the MLRO. The reason code behind a decision is visible only to the role COMPLIANCE_ANALYST.
• ROUTE_STANDARD: “This payment needs extra checks, so it can’t be sent instantly. You can send it as a standard transfer and we’ll update you.”
• REJECT: “We can’t complete this payment. Please contact us if you need help.”
FR-09 Reservation and hold expiry. The reservation is created in the same atomic step as the balance check. A hold that is not submitted within 120 seconds is released by a sweep job that runs every 15 seconds, and the payment is set to REJECTED with the reason HOLD_EXPIRED.
FR-10 CSM submission and circuit breaker.
• The 10-second timer starts when the message is handed to the CSM connector.
• The circuit breaker opens after 5 consecutive transport failures within 10 seconds. While it is open, new instant payments are rejected immediately with PAY-5001 and the customer is offered a standard transfer.
• After 30 seconds one probe payment is allowed. Three consecutive successes close the breaker. These values are parameters to agree with engineering and the vendor.
FR-12 UNKNOWN protocol and late confirmations.
• A payment is set to UNKNOWN when no final status arrives within 10 seconds of submission. The hold stays.
• The payment is never resubmitted, under the same or a new identifier. The orchestrator and the API both block it.
• Status inquiries go to the CSM at +15 seconds, +60 seconds and +5 minutes.
• A late final status, at any time, is processed once through the normal ACCEPTED or REJECTED path. A duplicate or conflicting status is ignored and logged (F09).
• If the last inquiry still returns nothing, the payment moves to the Exceptions queue with severity High and Payments Operations is alerted. The status stays UNKNOWN until a final status or an approved resolution is recorded.
FR-13 Atomic ledger posting. The status change and both journal lines are written in one transaction. The journal id is derived from the payment id, so a retry cannot post twice. Notifications go out through an outbox after the commit. If the transaction fails, the status does not change and the event is retried.
FR-14 Append-only audit events. Each event stores the event id, payment id, type, from and to status, actor (system, customer or user id), UTC timestamp, detail and a hash chained to the previous event. The application role has insert and select rights only. A daily job anchors the chain hash in a separate store so tampering is detectable.
FR-15 Masking, access and retention. IBANs appear masked (for example IE23 xxxx xxxx 5678) in logs and the operations console. Unmasking needs the role PAYMENT_INVESTIGATOR and is itself logged. Data is encrypted at rest and a retention job removes it after the retention period.
FR-16 Reconciliation matching and break classification. The match key is E2E id plus amount plus currency. Cycles run hourly, and the daily run completes once the CSM statement arrives (target 06:00 CET).
Type	Rule	Default action
B1 Missing at CSM	Bank payment ACCEPTED, no CSM settled record for the E2E id on the settlement date	Investigate, never auto-reverse
B2 Missing at bank	CSM settled record with no bank payment	Post to suspense 1990, then debit the customer, recall, or write off
B3 Amount mismatch	Both present, amount or currency differs	Investigate with both messages
B4 Duplicate at CSM	Two CSM records for one E2E id	Recall one, inform Finance
B5 Status mismatch	CSM settled, bank shows UNKNOWN or REJECTED	Confirm or correct under maker-checker
B6 Timing difference	Present on one side only, appears on the other in the next cycle	Auto-close when matched
FR-17 Break assignment, ageing and escalation. Breaks are auto-assigned by type within 1 hour. At 24 hours they escalate to the Team Lead and at 48 hours to the Finance Controller. A break above €10,000 escalates when it is created. Query Q6 reports the ageing.
FR-18 Manual adjustment control. The checker is always a different user from the maker (PAY-4101). A reason code and evidence are mandatory. Each adjustment posts a journal linked to the payment and the break. Direct database changes are prohibited (F14).
Adjustment	Maker	Checker
Up to €1,000	Operations Analyst	Operations Team Lead
€1,000.01 to €10,000	Operations Team Lead	A different Operations Team Lead
Above €10,000, or any write-off	Operations Team Lead	Finance Controller
An approval above the checker’s limit is refused with PAY-4102 until it is escalated.
FR-19 Daily ledger tie-out and close gate. When the CSM statement arrives, or at 06:00 CET, the system compares the day’s movement on account 1120 with the statement movement (Query Q4). The difference must be exactly 0.00. A missing or corrupt statement sets the reconciliation to BLOCKED and alerts the Finance Controller and the Operations Lead. Sign-off stays disabled until every difference is explained by resolved breaks or approved adjustments, and the sign-off itself is recorded in the audit trail.
6.4 Error code catalogue
Code	HTTP	Meaning	Retry
PAY-4001	422	Insufficient available balance	After top-up
PAY-4002	422	Daily limit exceeded	After the limit resets or is changed
PAY-4003	422	Invalid IBAN	After correction
PAY-4004	422	Payee verification mismatch not acknowledged	After acknowledgement
PAY-4005	401	Authentication failed, expired, or no longer matches amount and payee	After re-authentication
PAY-4006 to PAY-4010	422	Invalid amount, payee name, reference, idempotency key, or ineligible account	After correction
PAY-4091	409	Idempotency key reused with a different request	Client defect, new key
PAY-4092	409	Possible duplicate, customer confirmation required	After confirmation
PAY-4101	403	Maker and checker are the same user	Different checker
PAY-4102	403	Amount above the role limit	After escalation
PAY-4231	422	Compliance outcome, neutral wording only	No
PAY-5001	503	CSM unavailable, circuit breaker open	Standard transfer or later
PAY-5002	202	Status unknown, being confirmed	Do not resend, poll the status
PAY-5101 to PAY-5199	200	Final rejection from the CSM, mapped in 6.5	See 6.5
6.5 CSM reason-code mapping
An explicit rejection is final and releases the hold. Silence is never a rejection: it is UNKNOWN. Codes are illustrative and must be confirmed against the current scheme rulebook.
CSM reason (ISO 20022)	Meaning	Internal code	Customer message	Retry
AC01	Incorrect account number	PAY-5101	The payee’s account details look incorrect. Check the IBAN.	After correction
AC04	Closed account	PAY-5102	The payee’s account can’t receive payments.	No
AG01	Transaction forbidden	PAY-5103	This payment can’t be completed.	No
AM04	Insufficient funds on our settlement account	PAY-5104	We couldn’t send this right now. Try again in a few minutes or send a standard transfer.	Yes, and alert Treasury (F15)
AB05, AB06	Explicit timeout rejection	PAY-5105	We couldn’t confirm this payment in time, so it was not sent. Please try again.	Yes
RR04	Regulatory reason	PAY-4231	Neutral wording from FR-08	No
MS03	No specific reason given	PAY-5199	We couldn’t send this payment. Try again or contact us.	Once
Failed-settlement retries. Instant payments make a single attempt. A new attempt is a new customer instruction with a new key, so a retry can never duplicate. Standard-transfer fallback payments retry automatically at the next three settlement windows, then move to the Exceptions queue.
