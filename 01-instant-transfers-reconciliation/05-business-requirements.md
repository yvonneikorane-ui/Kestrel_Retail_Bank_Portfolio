5. Business requirements (BRD excerpt)
5.1 Business objectives
ID	Objective	Success measure
BO-1	Offer instant outbound euro transfers around the clock	p95 time to final status of 10 seconds or less
BO-2	Remove duplicate debits	Fewer than 1 per 100,000 submissions
BO-3	Know the outcome of every payment	No payment in UNKNOWN beyond 15 minutes without an owner
BO-4	Reconcile the same day and correct under control	Daily close by 06:00 CET, no unapproved adjustments
BO-5	Be compliant by default	No audit findings on segregation of duties or record keeping
5.2 Business requirements and rules
Each requirement is a testable rule with a MoSCoW priority, an owner and the driver behind it. Section 8 traces every one to functional specs, stories and tests.
ID	Requirement	Priority	Owner	Driver
BR-01	An outbound instant transfer reaches a final status within 10 seconds, 24 hours a day, every day. If no final status arrives in time the payment becomes UNKNOWN (BR-05) and is never silently failed.	Must	Head of Payments	Regulation
BR-02	Funds are reserved on the available balance before a payment is sent. The reservation is released on rejection and consumed by a single ledger posting on acceptance. Nothing is posted before a final status.	Must	Head of Payments	Control
BR-03	One customer instruction produces exactly one payment, one reservation and at most one debit, however many times it is submitted. A near-duplicate (same payee, amount and reference within 120 seconds, new key) needs explicit customer confirmation.	Must	Head of Payments	Incident
BR-04	Every payment is authenticated with strong customer authentication bound to the amount and payee. The payee name is verified before authorisation, and a mismatch needs an explicit, logged acknowledgement.	Must	Head of Digital Channels	Regulation
BR-05	A payment with no final status is UNKNOWN. It is never resubmitted and its hold is never released until a final status is recorded. Status is inquired at 15 seconds, 60 seconds and 5 minutes, then escalated. The customer is told not to resend.	Must	Payments Operations Lead	Incident
BR-06	Every payment receives a real-time risk and sanctions decision inside the latency budget: approve, step-up, route to standard, or reject. Screening rules are owned by Compliance.	Must	MLRO	Regulation
BR-07	Customers are never told that a payment was stopped for sanctions or AML reasons. Only Compliance-approved neutral wording is shown, and reason codes are visible to Compliance roles only.	Must	MLRO	Regulation
BR-08	Every state change, decision and manual action is written to an append-only audit trail (who, what, when, why). Records are kept for 7 years. Personal data is masked in logs and unmasked only by role.	Must	Head of Risk and Controls	Regulation, Audit
BR-09	Every manual ledger adjustment, forced status change, write-off or recall decision needs two different authorised users within role limits: analyst proposes up to €1,000, team lead approves up to €10,000, above that the Finance Controller approves.	Must	Head of Risk and Controls	Audit
BR-10	Payments are reconciled against CSM settlement records every hour and at daily close. Every difference is classified (B1 to B6) and none is closed without a recorded reason.	Must	Payments Operations Lead	Control
BR-11	Breaks are assigned within 1 hour and escalated at 24 hours (Team Lead) and 48 hours (Finance Controller). A break above €10,000 escalates immediately.	Should	Payments Operations Lead	Audit
BR-12	The day’s movement on the CSM settlement account must equal the CSM statement. Any unexplained difference blocks the daily close sign-off.	Must	Finance Controller	Control
BR-13	A customer can ask for a recall of an erroneous or duplicate payment. Fraud recalls are handled by Fraud Operations. Outcomes post as a separate linked return.	Should (Release 2)	Payments Operations Lead	Customer
MoSCoW summary. Must: BR-01 to BR-10 and BR-12. Should: BR-11 and BR-13. Could: a customer-facing payment timeline in the app. Won’t (Release 1): FX transfers with quote locking, inbound instant payments, card chargebacks, automatic write-offs.
5.3 Risks, assumptions and dependencies
Item	Type	Mitigation	Owner
CSM response time rises above 6 seconds at peak and UNKNOWN volume grows	Risk	Contracted response-time SLA, circuit breaker, UNKNOWN protocol, alert on Query Q1	Head of Payments
Sanctions thresholds are too tight and customers lose instant delivery	Risk	Track the route-to-standard rate and review thresholds monthly with the MLRO	MLRO
CSM files lack a usable E2E id for some payment types	Risk	Profile real files in discovery and make E2E id mapping a UAT entry criterion	BA
Operations capacity in the first weeks after go-live	Risk	Staffed rota, queue dashboard, rollback triggers (section 13)	Payments Operations Lead
Treasury agrees the pre-funding policy	Dependency	Liquidity alert on AM04 rejections (F15)	Head of Payments
CSM certification slot is available before UAT exit	Dependency	Book the slot at kickoff	Head of Payments
Legal confirms the 7-year retention period	Assumption	Make retention a parameter and confirm before the purge job is built	Head of Risk and Controls
5.4 Glossary
Term	Meaning
CSM	Clearing and settlement mechanism that routes instant payments between banks and settles them
E2E id	End-to-end id set by the bank at initiation. It stays unchanged along the payment chain and is the main reconciliation key
Hold (reservation)	Amount blocked on the available balance before sending. It is not yet a ledger posting
Idempotency key	Client-generated unique value that lets the server recognise a repeated submission of the same instruction
UNKNOWN	A payment that was sent and has no definitive answer yet
Break	A difference between the bank’s records and the CSM’s records
Maker-checker	Two different authorised users: one proposes, the other approves
Suspense	Temporary ledger account for items that cannot yet be assigned
Tipping-off	Telling a customer that a payment was stopped or reported for financial-crime reasons
