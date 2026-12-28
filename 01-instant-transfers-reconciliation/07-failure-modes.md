7. Failure-mode catalogue
One rule runs through every row: never guess a money outcome. If the system does not know, it says UNKNOWN, keeps the money held and asks the source of truth. Each failure has a defined behaviour, a way to detect it and a test (section 12). F13 shows how the design extends to foreign-exchange transfers in a later phase.
ID	What goes wrong	What the system does	Detection and control
F01	Double-click or network replay: the same request arrives twice with the same key	The second request returns the stored response. No second payment or hold (FR-03)	Unique constraint on customer and key. Query Q3 returns nothing
F02	The customer re-enters the same payment 30 seconds later with a new key	Warning PAY-4092, confirmation needed, acknowledgement stored (FR-04)	near_duplicate_ack flag, Query Q3
F03	The CSM gives no answer within 10 seconds	UNKNOWN, hold kept, no resubmission, inquiries at 15 s, 60 s and 5 min (FR-12)	Query Q1, alert at 15 minutes
F04	A late confirmation arrives after UNKNOWN, or the customer retries while UNKNOWN	The late status is processed once. A retry with the same details triggers the near-duplicate warning, because the window stays open while the payment is UNKNOWN (FR-04, FR-12)	Audit trail, Query Q3
F05	The CSM link is down (full outage)	Circuit breaker opens, new instant payments are rejected fast with PAY-5001 and a standard transfer is offered, holds are released (FR-09, FR-10)	Technical alert, Operations notified
F06	The payee-verification service is unavailable (partial outage)	The customer is warned and may proceed with an acknowledgement under a €1,000 limit (FR-06)	Vendor SLA monitoring, share of UNAVAILABLE results
F07	The risk engine does not answer within 400 ms	Degraded rules with a €500 limit, payment flagged for post-event review (FR-07, FR-02)	Review queue, alert if degraded mode lasts over 5 minutes
F08	The balance changes between the check and the reservation (race)	Check and reservation are one atomic conditional update. The loser gets PAY-4001 (FR-02)	Concurrency test in UAT
F09	The CSM sends duplicate, conflicting or out-of-order status messages	The consumer is idempotent and a final status never moves backwards. The extra message is logged (FR-12)	Audit trail, alert on conflicts
F10	The CSM statement or settlement file is late, missing or corrupt at daily close	Reconciliation is set to BLOCKED, an alert is sent and sign-off is disabled (FR-19)	Job monitoring, TC-16
F11	The app crashes or loses connection after the customer confirms	The customer reopens the app and the status is read by payment id. A replay with the same key returns the stored result (FR-03, FR-21)	Status endpoint, Query Q1
F12	A maker approves their own adjustment, or approves above their limit	Refused with PAY-4101 or PAY-4102 and logged (FR-18)	Audit review, TC-13, TC-14
F13	An FX quote expires before the customer confirms (later phase)	The quote carries an id and a validity of 30 seconds (parameter). Confirming after expiry returns a new quote, and a double confirm is caught by the idempotency key on the quote	Design hook only. The E2E id and idempotency rules already cover it
F14	Someone fixes data directly in production	Not allowed. People have read-only database access and every correction goes through the adjustment workflow (FR-18)	Access review, audit trail
F15	Liquidity shortfall: the CSM rejects with AM04	The hold is released, the customer is offered a retry or a standard transfer, and Treasury is alerted (FR-11)	Alert on the AM04 count in the last hour
F16	Clock skew or a daylight-saving change around the daily cut	Timestamps are stored in UTC and the business day is defined in CET (FR-19)	Reconciliation test on both clock-change dates
