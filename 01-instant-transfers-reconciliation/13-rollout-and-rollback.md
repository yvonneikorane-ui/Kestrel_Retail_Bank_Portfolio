13. Rollout and rollback triggers
13.1 Staged rollout behind a feature flag per customer cohort. Durations and thresholds are proposals to agree with Operations and Finance.
Stage	Audience	Duration	Move on when
0	Bank employees’ own accounts	1 week	No Sev1 or Sev2 defects, Q3 and Q5 clean, daily close balanced
1	5% of retail customers	1 week	No rollback trigger hit, UNKNOWN rate and p95 inside target
2	25% of retail customers	1 week	As stage 1, and the Operations queue stays inside its SLAs
3	All retail customers	Then two weeks of hypercare	Product Owner, Operations Lead and Finance Controller agree
13.2 Rollback triggers
Trigger	Threshold	Action
Duplicate debit without customer acknowledgement (Q3)	1 or more	Stop the rollout, switch the cohort back to standard transfers, investigate
Unbalanced journal (Q5)	1 or more	Disable instant payments, open a joint Finance and Engineering incident
Payments in UNKNOWN beyond 15 minutes (Q1)	More than 10, or above 0.5% of the hour’s payments	Switch the cohort back and investigate the CSM link
p95 time to final status	Above 8 seconds for 15 minutes	Reduce the cohort, and disable it if not recovered within 30 minutes
Reconciliation breaks	Above 1% of daily volume, or the daily close blocked two days running	Pause the next stage
Manual adjustment without a second approver	Any	Stop and inform Internal Audit
13.3 Rollback mechanics. Rollback switches the cohort back to the standard transfer flow with the feature flag. In-flight instant payments finish normally. UNKNOWN payments stay under the protocol. Holds that were never submitted are released by the sweep job. Nothing is deleted: the audit trail and reconciliation keep covering every payment that was sent. During hypercare Operations runs Q1, Q3, Q5 and Q6 every morning and the results go to the Product Owner.
