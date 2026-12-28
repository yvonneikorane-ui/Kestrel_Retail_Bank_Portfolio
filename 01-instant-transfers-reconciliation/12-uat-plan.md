12. UAT plan
12.1 Objective, scope and roles
• Objective: confirm that Release 1 meets BR-01 to BR-12 in a production-like environment, run by business users with synthetic customers and the CSM test endpoint.
• Scope: every Must story. Recall (Release 2, TC-22) is listed but deferred.
• Environment: mirrors the production topology, connected to the CSM and payee-verification test endpoints, loaded with the seed data from section 10, clocks in UTC, daily reconciliation scheduled as in production.
• Roles: UAT lead is the Payments Operations Lead. Business testers are operations analysts and team leads. A Compliance delegate observes. A Finance tester runs the close. The QA Lead triages defects. I design the scenarios and keep the traceability. Engineering fixes.
12.2 Entry and exit criteria
	Criteria
Entry	All Release 1 stories passed system test. E2E id mapping verified on real CSM test files. Roles and limits configured. Test data loaded. CSM test slot booked
Exit	100% of Must test cases passed. No open Sev1 or Sev2 defect, and every Sev3 has a workaround and a date. The UAT-day reconciliation balances (Q4 returns BALANCED and Q5 returns 0 rows). An audit sample of 25 payments rebuilds end to end without gaps (TC-19)
Sign-off	Product Owner, Payments Operations Lead, Finance Controller and the MLRO delegate
Severity	Meaning	Response
Sev1	Money wrongly moved, duplicate debit, unbalanced journal, or a control bypassed	Stop testing and fix immediately
Sev2	Wrong status or error code, or a control path that fails but has a workaround	Fix before exit
Sev3	Wording, cosmetic or minor usability	Fix by an agreed date
12.3 Test cases
Positive, negative and boundary cases, each traced to the requirement it proves (section 8).
ID	Type	Scenario	Expected result	Traces
TC-01	Positive	€25.00 to a valid IBAN, payee check MATCH	ACCEPTED in 10 s or less, hold consumed, one journal DR 2010 and CR 1120	BR-01, BR-02
TC-02	Positive	The same request sent twice with the same key within 2 seconds	One payment and one hold. The second response is identical and marked as a replay	BR-03
TC-03	Negative	IBAN with a bad checksum	PAY-4003, no hold, validation event logged	BR-02
TC-04	Boundary	Amount equal to the available balance, then 0.01 more	The first is reserved, the second returns PAY-4001	BR-02
TC-05	Boundary	Amount equal to the remaining daily limit, then 0.01 more	The first proceeds, the second returns PAY-4002	BR-02
TC-06	Negative	CSM rejects with AC04	REJECTED, hold released, no journal, mapped message PAY-5102	BR-01, BR-02
TC-07	Negative	CSM gives no answer for 10 seconds	UNKNOWN, hold kept, no resubmission, inquiries at 15 s, 60 s and 5 min	BR-05
TC-08	Edge	A late ACSC arrives 3 minutes after UNKNOWN, then a duplicate ACSC	ACCEPTED once, exactly one journal, the second message ignored and logged	BR-05, BR-02
TC-09	Edge	Same details, new key, after 90 seconds; then with confirmation	PAY-4092 first. With the flag it proceeds and near_duplicate_ack is true	BR-03
TC-10	Compliance	A synthetic sanctions test name	ROUTE_STANDARD, neutral text only, reason visible to the Compliance role only, audit event written	BR-06, BR-07
TC-11	Negative	Amount edited after authentication	PAY-4005 and a new authentication is required	BR-04
TC-12	Edge	Payee check returns NO_MATCH	Warning, PAY-4004 until acknowledged, acknowledgement stored	BR-04
TC-13	Control	A maker tries to approve their own adjustment	PAY-4101, nothing posted, attempt logged	BR-09
TC-14	Control	A team lead approves an adjustment of €12,000	PAY-4102 and routing to the Finance Controller. Their approval posts one journal	BR-09
TC-15	Recon	Seed one missing-at-CSM, one missing-at-bank and one amount mismatch	Three breaks of types B1, B2 and B3 with ageing timers started	BR-10
TC-16	Recon	The CSM statement has not arrived by 06:00 CET	Reconciliation BLOCKED, alert sent, sign-off disabled	BR-10, BR-12
TC-17	Recon	The ledger movement differs from the statement by 0.01	BLOCK_SIGN_OFF until the difference is explained	BR-12
TC-18	Resilience	The CSM link is down	The breaker opens after 5 failures, PAY-5001 with a standard-transfer offer, no orphan holds after 120 seconds	BR-01, BR-02
TC-19	Audit	Sample 25 payments	Complete event chain with actor and timestamp, the hash chain verifies, no gaps	BR-08
TC-20	Control	A break stays open for 24 and then 48 hours	Escalates to the Team Lead, then the Finance Controller. Above €10,000 it escalates at creation	BR-11
TC-21	Performance	60 payments per second for 30 minutes	Internal processing at p95 of 1.05 s or less, no duplicates, Q5 returns 0 rows	BR-01
TC-22	Release 2	Recall of an accepted payment	A separate linked return journal, the original stays ACCEPTED	BR-13
12.4 Execution rhythm. Two weeks. A daily stand-up with the UAT lead, defect triage twice a day, and a reconciliation and close run every morning on the previous day’s test payments, so reconciliation is tested as it would be used. Each test case records tester, date, evidence and result, and the RTM is updated when a case passes.
