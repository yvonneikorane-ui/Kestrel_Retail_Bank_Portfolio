8. Requirements traceability matrix (RTM)
An auditor starts from a business rule and reads right to the tests. QA starts from a test and reads left to the rule. When a rule changes, the row shows which specs, stories and tests to revisit.
BR	Business requirement	Functional specs	User stories	Test cases	Priority
BR-01	Final status within 10 seconds, 24/7	FR-10, FR-11, FR-21	US-06, US-07, US-08, US-19	TC-01, TC-06, TC-18, TC-21	Must
BR-02	Reserve first, post once	FR-01, FR-02, FR-09, FR-11, FR-13	US-01, US-06, US-07, US-12	TC-01, TC-03, TC-04, TC-05, TC-06, TC-08	Must
BR-03	One instruction, at most one debit	FR-03, FR-04	US-04, US-05	TC-02, TC-09	Must
BR-04	Authentication and payee verification	FR-05, FR-06	US-02, US-03	TC-11, TC-12	Must
BR-05	UNKNOWN protocol	FR-12, FR-21	US-09, US-19	TC-07, TC-08	Must
BR-06	Real-time risk and sanctions decision	FR-07	US-10	TC-10	Must
BR-07	No tipping-off	FR-08	US-11	TC-10	Must
BR-08	Audit trail, retention, data protection	FR-14, FR-15	US-13	TC-19	Must
BR-09	Maker-checker on manual actions	FR-18	US-17, US-18	TC-13, TC-14	Must
BR-10	Reconciliation and break taxonomy	FR-16	US-14	TC-15, TC-16	Must
BR-11	Break ageing and escalation	FR-17	US-15, US-18	TC-20	Should
BR-12	Ledger tie-out and close gate	FR-19	US-16	TC-16, TC-17	Must
BR-13	Recall and return	FR-20	US-20	TC-22	Should (R2)
Coverage check. Every requirement has at least one functional spec, one story and one test. The controls that auditors sample most (BR-05, BR-09, BR-12) each have two or more tests, and BR-02 has six.
Worked example. BR-05 says an unanswered payment is never resubmitted and its hold is never released. FR-12 turns that into the inquiry schedule and the late-confirmation rule. US-09 carries the Gherkin criteria. TC-07 proves the hold stays, and TC-08 proves a late confirmation posts exactly once.
