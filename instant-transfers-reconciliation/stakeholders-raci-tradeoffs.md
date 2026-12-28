## 2. Scope, regulatory drivers and constraints
| -- | -- |
| In scope (Release 1)	| Out of scope (later phases) |
| Outbound instant euro transfers from mobile and web	| Inbound instant payments |
| Payee verification, authentication and risk decision	| Cross-border and FX transfers (design hook in F13) |
| Reservation, CSM submission and final-status handling	| Card payments and chargebacks |
| UNKNOWN-status protocol and customer messaging	| Business banking and bulk payments |
| Ledger posting and audit trail	| Treasury pre-funding of the settlement account |
| Hourly and daily reconciliation, break workflow, maker-checker	| Sanctions list management |
| Recall request and return processing (Release 2 stories)	|

## Regulatory drivers (illustrative)
| -- | -- | -- |
| Driver	| What it means for requirements	| Where it lands |
| Instant payments regulation (euro area): 24/7 transfers, funds in seconds, payee verification, same price as standard transfers	| No batch cut-off for instant payments, verify the payee before authorization, no instant surcharge	| BR-01, BR-04 |
| PSD2 strong customer authentication	| Authentication tied to the amount and the payee (dynamic linking)	| BR-04 |
| AML, counter-terrorist financing and sanctions rules	| Real-time risk decision, screening approach agreed with Compliance, no tipping-off, record keeping	| BR-06, BR-07, BR-08 |
| GDPR	| Data minimization, masking, role-based access, retention	| BR-08 |
| Operational resilience rules (for example DORA in the EU)	| Incident detection, tested fallbacks, vendor oversight | Section 7, BR-05 |
| Financial control expectations	| Segregation of duties and books that balance every day	| BR-09, BR-12 |
## Constraints and assumptions (simulated)
*	Euro only, one CSM (clearing and settlement mechanism) connection, with a 10-second maximum from submission to final status.
*	The bank pre-funds a settlement account at the CSM. Treasury manages the funding level (out of scope), but a liquidity rejection must alert Treasury (F15).
*	The core ledger stays the system of record for balances. The new orchestration service sits in front of it.
*	Payment and audit records are retained for 7 years (assumption, to be confirmed with Legal and Compliance).
*	All timestamps are stored in UTC. The business day closes at 00:00 CET and end-of-day reconciliation completes by 06:00 CET.

