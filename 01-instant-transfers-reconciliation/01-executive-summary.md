## Executive summary and problem statement
Kestrel Retail Bank (fictional) sends about 600,000 outbound euro transfers a month through a payment engine built around daily cut-off windows. Customers wait hours for confirmation. When the app times out and the customer taps again, the bank can debit twice: about 420 duplicate debits per 100,000 submissions in the baseline sample. Payments Operations then spends two working days matching the bank’s records against the clearing system’s settlement files in spreadsheets, so a payment that settled but was never booked can sit in suspense for days.
This case study defines the replacement: an instant-transfer flow that reserves funds before sending, treats an unanswered payment as a first-class UNKNOWN state, never resubmits blindly, reconciles itself hourly, and routes every manual correction through maker-checker approval.

## Who loses money or time today
* **Customers:** transfers made after the 16:00 cut-off arrive the next business day, the app shows “pending” for hours, and a retry after a timeout can cause a second debit.
* **Contact centre:** 18% of transfer-related contacts are “where is my payment?”. Each duplicate costs about 14 minutes of handling plus a manual reversal, roughly 590 hours a month.
* **Payments Operations:** three analysts reconcile by hand and finish at T+2 business days.
* **Finance:** about €2.1M sits in suspense at month-end, and the daily close relies on manual explanations.
* **Compliance and Audit:** suspense adjustments are approved by email with no system-enforced second approver, which Internal Audit raised as a finding.

## What triggers the change
* **Regulation:** euro payment providers must offer instant credit transfers around the clock with payee verification (illustrative, see section 2).
* **Audit:** the open finding on manual adjustments.
* **Cost:** duplicate handling, manual reconciliation effort and the carrying cost of aged suspense items.

## How I worked (simulated)
* Event-storming workshop with Payments, Operations and Finance to surface every state a payment can be in.
* Walkthroughs with the reconciliation analysts, plus profiling of three months of payment and clearing files in SQL.
* Rule reviews with Compliance and Fraud before any requirement was written down, so the 10-second limit shaped the rules instead of breaking them later.
* Three-amigos sessions (BA, engineer, tester) on every story before it entered a sprint.

## Target KPIs (all baseline figures are synthetic)
| -- | -- | -- | -- |
| KPI	| AS-IS baseline | Target six months after go-live | Measured by |
| Time to final status (p95) | Hours; next business day after cut-off | 10 seconds or less | Payment timestamps |
| Duplicate debits per 100,000 submissions | 420	| Under 1	| Query Q3 |
| Payments in UNKNOWN beyond 15 minutes	| Not tracked	| 0	| Query Q1 |
| Reconciliation breaks older than 48 hours	| About 1,150 open items	| Under 0.1% of daily volume	| Query Q6 |
| Reconciliation completion	| T+2 business days	| Hourly cycles, daily close by 06:00 CET	| Job logs, Query Q4 |
| “Where is my payment?” contacts	| 18% of transfer contacts	| Under 5%	| CRM tags |
| Manual adjustments without a second approver | Not measurable (approved by email)	| 0	| Adjustment audit trail |
