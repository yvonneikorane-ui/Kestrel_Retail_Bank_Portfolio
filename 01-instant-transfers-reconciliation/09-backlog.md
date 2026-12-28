9. Agile backlog
9.1 Epics
Epic	Name	Stories
E1	Payment initiation and validation	US-01, US-02, US-03
E2	Duplicate protection	US-04, US-05
E3	Orchestration and CSM submission	US-06, US-07, US-08
E4	UNKNOWN-status handling	US-09
E5	Risk and compliance decisioning	US-10, US-11
E6	Ledger and audit	US-12, US-13
E7	Reconciliation and daily close	US-14, US-15, US-16
E8	Operations controls	US-17, US-18
E9	Customer servicing	US-19, US-20
9.2 Story map
ID	Epic	Story	Priority	Points	Release	Traces
US-01	E1	As a customer, I want my transfer details validated before anything is reserved, so that I find mistakes immediately	Must	5	R1	BR-02, FR-01, FR-02
US-02	E1	As a customer, I want to confirm with strong authentication tied to the amount and payee, so that nobody can change them after I approve	Must	5	R1	BR-04, FR-05
US-03	E1	As a customer, I want to see whether the payee name matches before I send, so that I avoid paying the wrong person	Must	5	R1	BR-04, FR-06
US-04	E2	As a customer, I want a double-tap to create only one payment, so that I am never debited twice	Must	5	R1	BR-03, FR-03
US-05	E2	As a customer, I want a warning when I repeat a payment I just made, so that I confirm it is intentional	Must	3	R1	BR-03, FR-04
US-06	E3	As Payments Operations, I want funds reserved before sending, so that failed payments never need a manual reversal	Must	8	R1	BR-01, BR-02, FR-09, FR-10
US-07	E3	As a customer, I want a clear final result within 10 seconds, so that I know whether my money was sent	Must	8	R1	BR-01, BR-02, FR-11
US-08	E3	As a customer, I want a fast, honest answer when instant payments are unavailable, so that I can choose a standard transfer	Must	5	R1	BR-01, FR-09, FR-10
US-09	E4	As Payments Operations, I want unanswered payments held and tracked, so that none is lost, repeated or released	Must	8	R1	BR-05, FR-12
US-10	E5	As Compliance, I want a real-time risk decision on every payment, so that risky payments are stopped or routed to review	Must	8	R1	BR-06, FR-07
US-11	E5	As the MLRO, I want neutral customer wording and restricted reason codes, so that we never tip off a customer	Must	3	R1	BR-07, FR-08
US-12	E6	As Finance, I want one balanced journal posted atomically with each accepted payment, so that the books never drift from payment status	Must	5	R1	BR-02, FR-13
US-13	E6	As an auditor, I want an append-only record of every event and action, so that I can reconstruct any payment	Must	5	R1	BR-08, FR-14, FR-15
US-14	E7	As a reconciliation analyst, I want payments matched to CSM records and breaks classified automatically, so that I only work real differences	Must	8	R1	BR-10, FR-16
US-15	E7	As the Operations Lead, I want breaks assigned and escalated by age, so that nothing ages unseen	Should	5	R1	BR-11, FR-17
US-16	E7	As the Finance Controller, I want the daily close blocked while any difference is unexplained, so that I only sign off balanced books	Must	5	R1	BR-12, FR-19
US-17	E8	As the Head of Risk, I want every adjustment to need a different approver within role limits, so that nobody can move money alone	Must	8	R1	BR-09, FR-18
US-18	E8	As an operations analyst, I want a break queue and a detail screen with evidence from both sides, so that I can resolve breaks quickly	Must	8	R1	BR-09, BR-11, FR-17, FR-18
US-19	E9	As a customer, I want live status and a notification when my payment finishes, so that I do not need to call	Should	5	R1	BR-01, BR-05, FR-21
US-20	E9	As a customer, I want to request a recall of an erroneous payment, so that I have a route to get money back	Should	8	R2	BR-13, FR-20
Release 1 holds 112 points. At an assumed velocity of 28 points per two-week sprint (a planning parameter), that is four sprints. Release 2 adds the recall story.
9.3 Non-functional requirements
Category	Requirement
Performance	Internal processing adds at most 1.05 seconds at p95 (budget in 4.3). Final status in 10 seconds or less at p95
Capacity	Sustain 60 payments per second for 30 minutes, about 10 times the expected peak of 6 per second
Availability	99.95% per month for the initiation API. Planned maintenance uses a drain mode that never drops in-flight payments
Idempotency	Exactly-once effect: at-least-once delivery on every message hop, with de-duplication by key or message id
Auditability	100% of status changes, decisions and manual actions logged, append-only, hash-chained, retained 7 years
Resilience	RPO 0 for payment, hold and journal data (synchronous replication), RTO 15 minutes. Circuit breaker and degraded modes as in section 7
Security	Least-privilege roles, MFA on the operations console, encryption in transit and at rest, IBAN masking
Data quality	Money stored as decimal (18,2), never floating point. Timestamps in UTC. E2E id unique
Observability	One correlation id across every hop. Dashboards and alerts for UNKNOWN age, circuit-breaker state, break counts and ageing
Accessibility	Customer screens meet WCAG 2.1 AA and status is never conveyed by colour alone
9.4 Acceptance criteria (Gherkin)
Ten of the twenty stories are written out in full, the ones where a wrong rule costs money or fails an audit. Each carries its trace in the first comment line.
US-01 Validate and reserve
# US-01 (BR-02, FR-01, FR-02)
Feature: Validate and reserve an instant transfer

  Background:
    Given customer 'C-1001' is authenticated with SCA
    And the daily limit remaining is EUR 5000.00

  Scenario Outline: Invalid instructions are refused before any funds are touched
    Given the available balance is EUR 10000.00
    When the customer submits <amount> to IBAN '<iban>'
    Then the API returns HTTP 422 with code '<code>'
    And no reservation is created
    And a validation event is written to the audit trail

    Examples:
      | amount  | iban                   | code     |
      | 0.00    | IE23KEST90000012345678 | PAY-4006 |
      | 10.005  | IE23KEST90000012345678 | PAY-4006 |
      | 25.00   | IE24KEST90000012345678 | PAY-4003 |
      | 5000.01 | IE23KEST90000012345678 | PAY-4002 |

  Scenario Outline: Balance boundary
    Given the available balance is EUR <balance>
    When the customer submits EUR 500.00 to IBAN 'IE23KEST90000012345678'
    Then the outcome is '<outcome>'

    Examples:
      | balance | outcome  |
      | 500.00  | RESERVED |
      | 499.99  | PAY-4001 |
US-04 Idempotent submission
# US-04 (BR-03, FR-03)
Feature: Idempotent payment submission

  Scenario: Double-tap sends the same request twice
    Given a payment request with Idempotency-Key 'k-7c1e'
    When the same request is received twice within 2 seconds
    Then exactly one payment exists for that key
    And exactly one hold of EUR 120.00 exists
    And the second response equals the first and carries 'Idempotent-Replay: true'

  Scenario: Key reused with a different request
    Given a payment exists for Idempotency-Key 'k-7c1e' with amount EUR 120.00
    When a request arrives with the same key and amount EUR 125.00
    Then the API returns HTTP 409 with code 'PAY-4091'
    And no new payment or hold is created
US-05 Near-duplicate warning
# US-05 (BR-03, FR-04)
Feature: Near-duplicate warning

  Scenario: Same payee, amount and reference within 120 seconds with a new key
    Given payment 'P1' of EUR 80.00 to payee 'X' with reference 'Invoice 44' was accepted 60 seconds ago
    When the customer submits the same details with a different Idempotency-Key
    Then the API returns HTTP 409 with code 'PAY-4092'
    And no hold is created

  Scenario: Customer confirms the repeat
    Given the API returned 'PAY-4092' for a new submission
    When the customer resubmits with confirm_possible_duplicate set to true
    Then the payment is processed
    And near_duplicate_ack is stored as true

  Scenario: A payment that is still UNKNOWN keeps the window open
    Given payment 'P1' has been UNKNOWN for 10 minutes
    When the customer submits the same details with a new key
    Then the API returns HTTP 409 with code 'PAY-4092'
US-07 Final status from the CSM
# US-07 (BR-01, BR-02, FR-11, FR-13)
Feature: Handle the final status from the CSM

  Scenario: Payment accepted
    Given payment 'P1' is SUBMITTED with a hold of EUR 120.00
    When the CSM returns status ACSC within 10 seconds
    Then the status becomes 'ACCEPTED'
    And one journal is posted with DR 2010 EUR 120.00 and CR 1120 EUR 120.00
    And the hold is consumed
    And the customer receives a 'Sent' notification

  Scenario Outline: Payment rejected
    Given payment 'P1' is SUBMITTED with a hold of EUR 120.00
    When the CSM returns status RJCT with reason '<reason>'
    Then the status becomes 'REJECTED' with code '<code>'
    And the hold is released and no journal is posted
    And the customer sees the mapped message for '<code>'

    Examples:
      | reason | code     |
      | AC04   | PAY-5102 |
      | AM04   | PAY-5104 |
      | AB06   | PAY-5105 |

  Scenario: A liquidity rejection alerts Treasury
    Given payment 'P1' is SUBMITTED
    When the CSM returns status RJCT with reason 'AM04'
    Then a liquidity alert with the rejected amount is sent to Treasury
US-08 Fail fast when the CSM is unavailable
# US-08 (BR-01, FR-09, FR-10)
Feature: Fail fast when the CSM is unavailable

  Scenario: Circuit breaker opens after repeated transport failures
    Given 5 consecutive submissions have failed within 10 seconds
    When the customer submits a new transfer
    Then the payment is rejected immediately with code 'PAY-5001'
    And no hold remains on the account
    And the customer is offered 'Send as standard transfer'

  Scenario: Breaker closes after successful probes
    Given the breaker has been open for 30 seconds
    When 3 consecutive probe payments succeed
    Then new instant payments are accepted again
US-09 UNKNOWN-status protocol
# US-09 (BR-05, FR-12)
Feature: UNKNOWN-status protocol

  Scenario: No response from the CSM within 10 seconds
    Given payment 'P1' is SUBMITTED with a hold of EUR 120.00
    When no final status is received within 10 seconds
    Then the status becomes 'UNKNOWN'
    And the hold is not released
    And the payment is not resubmitted under any identifier
    And status inquiries are sent at 15 seconds, 60 seconds and 5 minutes
    And the customer sees 'We are confirming your payment. Please do not send it again.'

  Scenario: Late confirmation arrives after UNKNOWN
    Given payment 'P1' is UNKNOWN
    When the CSM confirms ACSC 3 minutes after submission
    Then the status becomes 'ACCEPTED'
    And exactly one journal is posted
    And the customer is notified once

  Scenario: Duplicate confirmation is ignored
    Given payment 'P1' is 'ACCEPTED'
    When the CSM sends ACSC again for the same E2E id
    Then no second journal is posted
    And the extra message is written to the audit trail

  Scenario: Inquiries exhausted
    Given payment 'P1' is still UNKNOWN after the 5-minute inquiry
    Then 'P1' appears in the Exceptions queue with severity 'High'
    And Payments Operations is alerted
    And the hold stays in place until a final status or an approved resolution is recorded
US-11 Compliance-safe messaging
# US-11 (BR-07, FR-08)
Feature: Compliance-safe customer messaging

  Scenario: Sanctions screening returns a potential match
    Given the decision for payment 'P1' is 'ROUTE_STANDARD' with reason 'SANCTIONS_POTENTIAL_MATCH'
    When the customer sees the outcome
    Then the text is exactly the approved neutral template for ROUTE_STANDARD
    And the customer can choose 'Send as standard transfer'

  Scenario: Reason code visibility depends on role
  Given the same decision exists in the audit trail
    When a user with role 'COMPLIANCE_ANALYST' opens the payment
    Then the reason, the rule version and the reviewer are visible
    When a user with role 'OPERATIONS_ANALYST' opens the payment
    Then the reason is shown only as 'Compliance review'
US-14 Reconciliation and break classification
# US-14 (BR-10, FR-16)
Feature: Reconcile payments with CSM settlement records

  Scenario Outline: Breaks are classified
    Given settlement date 2026-12-01
    When the reconciliation cycle runs
    Then a break of type '<type>' is created for E2E id '<e2e>'

    Examples:
      | situation                              | e2e      | type               |
      | ACCEPTED in bank, absent in CSM file   | E2E-0002 | B1_MISSING_AT_CSM  |
      | in CSM file, no bank payment           | E2E-0011 | B2_MISSING_AT_BANK |
      | both present, 49.99 against 94.99      | E2E-0004 | B3_AMOUNT_MISMATCH |
      | CSM settled, bank shows UNKNOWN        | E2E-0005 | B5_STATUS_MISMATCH |

  Scenario: A timing difference closes itself
    Given payment 'E2E-0100' is ACCEPTED and appears in the CSM file of the next cycle
    When the next cycle runs
    Then the break 'B6_TIMING_DIFFERENCE' is closed automatically with reason 'MATCHED_NEXT_CYCLE'
US-16 Daily close gate
# US-16 (BR-12, FR-19)
Feature: Daily close gate

  Scenario Outline: Sign-off depends on an exact tie-out
    Given the movement on account 1120 for the day is EUR <gl_movement>
    And the CSM statement movement for the day is EUR <csm_movement>
    When the Finance Controller opens the daily close
    Then the close status is '<status>'

    Examples:
      | gl_movement | csm_movement | status         |
      | -720.49     | -720.49      | BALANCED       |
      | -720.49     | -720.48      | BLOCK_SIGN_OFF |

  Scenario: The CSM statement is missing
    Given the CSM statement has not arrived by 06:00 CET
    Then reconciliation is 'BLOCKED'
    And an alert goes to the Finance Controller and the Operations Lead
    And the sign-off action is disabled
US-17 Maker-checker on manual adjustments
# US-17 (BR-09, FR-18)
Feature: Maker-checker on manual adjustments

  Scenario: A different checker approves within the limit
    Given analyst 'U-11' proposed an adjustment of EUR 800.00 with reason code 'B5_CONFIRM'
    When team lead 'U-22' approves it
    Then one journal is posted and linked to the payment and the break
    And the audit trail records maker, checker, reason code and timestamps

  Scenario: A maker cannot approve their own proposal
    Given team lead 'U-22' proposed an adjustment of EUR 2500.00
    When 'U-22' tries to approve it
    Then the system refuses with 'PAY-4101' and nothing is posted

  Scenario: An approval above the checker limit
    Given an adjustment of EUR 12000.00 is proposed
    When a team lead tries to approve it
    Then the system refuses with 'PAY-4102' and routes it to the Finance Controller
Acceptance criteria for the other ten stories (summary)
Story	Key acceptance criteria
US-02	The token carries a hash of amount and payee and is valid for 5 minutes. Changing either after authentication returns PAY-4005 and requires a new authentication
US-03	MATCH, CLOSE_MATCH, NO_MATCH and UNAVAILABLE each show the defined message. NO_MATCH without an acknowledgement returns PAY-4004. The acknowledgement is stored with the payment
US-06	The balance check and the reservation are one atomic step. A hold not submitted within 120 seconds is released. A released hold leaves no ledger entry
US-10	A decision is returned within 400 ms at p95 with one of four outcomes. The rule version is logged. Degraded mode applies a €500 limit and flags the payment for review
US-12	The status change and both journal lines commit together or not at all. A retry cannot post twice. Every journal balances
US-13	Events are insert-only for the application role and each links to the previous one by hash. The daily anchor check detects a changed row. Export by payment id returns the full chain
US-15	Breaks are auto-assigned within 1 hour, escalate at 24 and 48 hours, and a break above €10,000 escalates at creation. Ageing is visible through Query Q6
US-18	The queue filters by type, age, amount and owner. The detail screen shows both records side by side with a masked IBAN. A maker sees no approve action on their own item
US-19	The status screen shows Sending, Sent, Declined or We are confirming. One push is sent on the final status. The UNKNOWN message tells the customer not to resend
US-20	A recall can be requested for an accepted payment inside the scheme window. Fraud recalls route to Fraud Operations. An accepted return posts a separate linked journal and the original payment stays ACCEPTED
Definition of done (all stories). Acceptance criteria pass in the automated suite. Audit events are verified for every state change the story touches. New error codes are in the catalogue. No Sev1 or Sev2 defect is open. The RTM row is updated.
