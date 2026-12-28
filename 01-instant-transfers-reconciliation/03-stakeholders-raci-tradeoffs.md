## 3. Stakeholders, RACI and trade-offs
## Key: 
PO = Head of Payments (product owner); DIG = Head of Digital Channels; OPS = Payments Operations Lead; FIN = Finance Controller; MLRO = Financial Crime Compliance; FRD = Fraud Risk Manager; SEC = CISO; RISK = Head of Risk and Controls; AUD = Internal Audit; ENG = Payments Platform and Core Ledger engineering; QA = QA Lead; VND = vendors (CSM connectivity, payee verification); CS = Customer Support Lead; BA = me. Every row has exactly one A.
| Activity	| A	| R	| C	| I |
| -- | -- | -- | -- | -- |
| Business rules and MoSCoW priorities	| PO	| BA	| MLRO, FIN, OPS, SEC	| ENG, QA, AUD |
| Risk and sanctions decision rules	| MLRO	| FRD, BA	| ENG, SEC	| PO, OPS |
| Orchestration and ledger build	| ENG	| ENG	| BA, SEC	| QA, OPS |
| CSM and payee-verification integration	| ENG	| ENG, VND	| BA, SEC	| PO, FIN |
| Reconciliation rules and break workflow	| OPS	| BA, ENG	| FIN, AUD	| PO |
| Maker-checker limits and segregation of duties	| RISK | BA, OPS	| FIN, AUD, SEC	| PO |
| Customer messages and screens | DIG	| BA	| MLRO, CS	| OPS |
| Test strategy and UAT sign-off	| PO	| QA, OPS, BA	| MLRO, FIN	| ENG, AUD |
| Go-live and rollback decision	| PO	| ENG	| OPS, SEC, MLRO, FIN	| All |
| Daily close sign-off	| FIN	| Finance analysts	| OPS	| AUD |

## Trade-offs I negotiated
| ID	| Tension	| Decision and rationale	| Cost accepted |
| -- | -- | -- | -- |
| T1	| Latency vs checks inside a 10-second limit	| Payee verification runs before the customer confirms, outside the budget. The risk decision and the fund reservation run in parallel inside it.	| The customer sees the verification result on the review screen before confirming |
| T2	| Sanctions potential matches: hold vs reject	| A manual review cannot finish in 10 seconds, so a potential match is not sent instantly. The customer sees Compliance-approved neutral wording and can send as a standard transfer that Compliance reviews.	| Some legitimate customers lose instant delivery; thresholds are reviewed monthly with the MLRO |
| T3	| UNKNOWN status: release the hold quickly vs keep it	| Keep the hold until a final status is known. Releasing it risks a payment that settles while the customer can spend the money again.	| Available balance can look lower for a few minutes; mitigated by clear messaging |
| T4	| Near-duplicate guard: block vs warn	| Warn and require confirmation when payee, amount and reference match a payment from the last 120 seconds. Blocking would stop legitimate repeats such as split rent.	| One extra tap for a small share of customers |
| T5	| Reconciliation: automate fully vs keep people in the loop	| Automate matching and classification, and auto-close only timing differences that clear in the next cycle. Never auto-post a financial adjustment.	| Operations still handles breaks B1, B2, B3 and B5 by hand |
| T6	| A dependency is down: fail open vs fail closed	| Payee verification down: proceed with a warning and a lower limit. Risk engine down: degraded rules, a lower limit and post-event review. CSM down: reject fast and offer a standard transfer (F05 to F07).	| Lower limits in degraded mode; some customers are asked to retry |
