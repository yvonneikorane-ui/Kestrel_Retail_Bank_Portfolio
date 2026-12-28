10. Data and integration specifications
All data is synthetic. The SQL is PostgreSQL-style and was run against a small seed set (10 payments, 8 CSM records), so every sample output in 10.4 is a real result and not typed by hand.
10.1 Core tables
-- Kestrel Retail Bank (simulated): core tables for instant transfers and reconciliation
CREATE TABLE payment (
  payment_id          UUID PRIMARY KEY,
  customer_id         VARCHAR(12)   NOT NULL,
  debtor_account_id   VARCHAR(12)   NOT NULL,
  creditor_iban_hash  CHAR(64)      NOT NULL,   -- SHA-256; the raw IBAN is stored encrypted elsewhere
  amount              NUMERIC(18,2) NOT NULL CHECK (amount > 0),
  currency            CHAR(3)       NOT NULL DEFAULT 'EUR',
  reference           VARCHAR(140),
  idempotency_key     UUID          NOT NULL,
  end_to_end_id       VARCHAR(35)   NOT NULL UNIQUE,
  status              VARCHAR(12)   NOT NULL,   -- CREATED, RESERVED, SUBMITTED, UNKNOWN, ACCEPTED, REJECTED
  status_reason       VARCHAR(10),
  near_duplicate_ack  BOOLEAN       NOT NULL DEFAULT FALSE,
  created_at          TIMESTAMPTZ   NOT NULL,
  submitted_at        TIMESTAMPTZ,
  final_at            TIMESTAMPTZ,
  settlement_date     DATE,
  UNIQUE (customer_id, idempotency_key)
);

CREATE TABLE csm_settlement_record (
  csm_record_id   BIGINT PRIMARY KEY,
  end_to_end_id   VARCHAR(35)   NOT NULL,
  amount          NUMERIC(18,2) NOT NULL,
  currency        CHAR(3)       NOT NULL,
  csm_status      VARCHAR(10)   NOT NULL,       -- SETTLED, REJECTED
  settlement_date DATE          NOT NULL,
  file_id         VARCHAR(30)   NOT NULL
);

CREATE TABLE csm_statement (
  statement_date  DATE PRIMARY KEY,
  opening_balance NUMERIC(18,2) NOT NULL,
  closing_balance NUMERIC(18,2) NOT NULL
);

CREATE TABLE gl_journal (
  journal_id   BIGINT PRIMARY KEY,
  payment_id   UUID,
  account_code VARCHAR(6)    NOT NULL,          -- 2010 customer, 1120 CSM settlement, 1990 suspense
  dr_cr        CHAR(2)       NOT NULL CHECK (dr_cr IN ('DR', 'CR')),
  amount       NUMERIC(18,2) NOT NULL CHECK (amount > 0),
  value_date   DATE          NOT NULL,
  entry_type   VARCHAR(20)   NOT NULL,          -- PAYMENT, ADJUSTMENT, RETURN
  maker_id     VARCHAR(12),
  checker_id   VARCHAR(12),
  posted_at    TIMESTAMPTZ   NOT NULL
);

CREATE TABLE recon_break (
  break_id      BIGINT PRIMARY KEY,
  recon_date    DATE          NOT NULL,
  break_type    VARCHAR(24)   NOT NULL,         -- B1_MISSING_AT_CSM ... B6_TIMING_DIFFERENCE
  end_to_end_id VARCHAR(35),
  amount_diff   NUMERIC(18,2) NOT NULL,
  status        VARCHAR(20)   NOT NULL,         -- OPEN, ASSIGNED, PENDING_APPROVAL, RESOLVED
  opened_at     TIMESTAMPTZ   NOT NULL,
  assigned_to   VARCHAR(12),
  resolved_at   TIMESTAMPTZ
);

CREATE TABLE payment_event (                    -- append-only audit trail (FR-14)
  event_id    BIGINT PRIMARY KEY,
  payment_id  UUID        NOT NULL,
  event_type  VARCHAR(30) NOT NULL,             -- STATUS_CHANGE, RISK_DECISION, MANUAL_ACTION
  from_status VARCHAR(12),
  to_status   VARCHAR(12),
  actor       VARCHAR(30) NOT NULL,             -- SYSTEM, CUSTOMER or a user id
  event_ts    TIMESTAMPTZ NOT NULL,
  detail      JSONB,
  prev_hash   CHAR(64),
  event_hash  CHAR(64)    NOT NULL
);
10.2 API contract
Method	Path	Purpose
POST	/v1/payments/instant	Create an instant payment (Idempotency-Key required)
GET	/v1/payments/{payment_id}	Read the status, used after UNKNOWN or an app restart
POST	/v1/payments/{payment_id}/recall	Request a recall (Release 2)
GET	/v1/ops/breaks	List breaks for the operations console (role-based)
POST	/v1/ops/breaks/{break_id}/proposals	Maker proposes a resolution
POST	/v1/ops/proposals/{proposal_id}/decision	Checker approves or returns the proposal
Rules: amounts are decimal strings, never floats. Timestamps are ISO 8601 in UTC. Every response carries a correlation id header. Errors use the catalogue in 6.4. Status codes: 200 final status, 202 still processing or UNKNOWN, 401 authentication, 403 role, 409 idempotency or duplicate conflict, 422 validation, 503 CSM unavailable.
Request
POST /v1/payments/instant
Idempotency-Key: 5b1f0c2e-7a64-4d0e-9c1b-0e3f7a9d2c11
X-SCA-Token: <token bound to amount and payee>
Content-Type: application/json
{
  "debtor_account_id": "A-2001",
  "creditor": { "name": "Synthetic Payee One", "iban": "IE23KEST90000012345678" },
  "amount": "120.00",
  "currency": "EUR",
  "reference": "Rent Dec",
  "payee_verification": { "result": "CLOSE_MATCH", "acknowledged": true },
  "confirm_possible_duplicate": false
}
200: final status
{
  "payment_id": "6f1d5f8e-2f3b-4c1e-8a9d-3b7e2c4d9a10",
  "end_to_end_id": "E2E-20261201-0000123",
  "status": "ACCEPTED",
  "amount": "120.00",
  "currency": "EUR",
  "final_at": "2026-12-01T09:00:05Z",
  "idempotent_replay": false
}
202: UNKNOWN
{
  "payment_id": "6f1d5f8e-2f3b-4c1e-8a9d-3b7e2c4d9a10",
  "status": "UNKNOWN",
  "code": "PAY-5002",
  "message": "We are confirming your payment. Please do not send it again.",
  "poll_url": "/v1/payments/6f1d5f8e-2f3b-4c1e-8a9d-3b7e2c4d9a10"
}
409: near-duplicate
{
  "code": "PAY-4092",
  "message": "This looks like a payment you just made. Confirm to send it again.",
  "retry_with": { "confirm_possible_duplicate": true }
}
10.3 Source-to-target field mappings
The adapter translates between the bank’s canonical model and the scheme’s ISO 20022 messages. Outbound credit transfer (pacs.008):
Source	Target element	Rule
payment.end_to_end_id	CdtTrfTxInf/PmtId/EndToEndId	Generated at initiation, at most 35 characters, unique, never changed
payment.payment_id	CdtTrfTxInf/PmtId/InstrId	Internal correlation id
payment.amount, currency	CdtTrfTxInf/IntrBkSttlmAmt	Decimal with 2 places, no rounding, currency as attribute
Debtor account IBAN	CdtTrfTxInf/DbtrAcct/Id/IBAN	Read from the core ledger, never from the client
Debtor name	CdtTrfTxInf/Dbtr/Nm	From the customer master, at most 70 characters
creditor.iban	CdtTrfTxInf/CdtrAcct/Id/IBAN	Decrypted only inside the adapter
creditor.name	CdtTrfTxInf/Cdtr/Nm	Trimmed to 70 characters
reference	CdtTrfTxInf/RmtInf/Ustrd	At most 140 characters
Generated	GrpHdr/MsgId and GrpHdr/CreDtTm	Message id unique per submission, time in UTC
Inbound status (pacs.002) and settlement statement (camt.053):
Source element	Target	Rule
pacs.002 TxInfAndSts/OrgnlEndToEndId	payment.end_to_end_id	Lookup key. An unknown id raises an alert
pacs.002 TxInfAndSts/TxSts	payment.status	ACSC to ACCEPTED, RJCT to REJECTED
pacs.002 TxInfAndSts/StsRsnInf/Rsn/Cd	payment.status_reason	Mapped to internal codes in 6.5
camt.053 Stmt/Bal with codes OPBD and CLBD	csm_statement opening and closing balance	Movement = closing minus opening (Query Q4)
camt.053 Ntry/NtryDtls/TxDtls/Refs/EndToEndId and Ntry/Amt	csm_settlement_record end_to_end_id and amount	One row per settled entry (Query Q2)
The adapter’s canonical form of an inbound rejection:
{
  "message_type": "pacs.002",
  "original_end_to_end_id": "E2E-20261201-0000123",
  "tx_status": "RJCT",
  "reason_code": "AC04",
  "received_at": "2026-12-01T09:00:03Z"
}
10.4 SQL for controls and reconciliation (tested on the synthetic seed set)
Sample outputs are for settlement date 2026-12-01, evaluated at 10:30 UTC. The seed set contains one payment of each problem type so each query has something to find.
Q1. Stuck payments: SUBMITTED for more than 30 seconds, or UNKNOWN for more than 15 minutes.
SELECT p.payment_id,
       p.end_to_end_id,
       p.status,
       p.amount,
       ROUND(EXTRACT(EPOCH FROM (now() - p.submitted_at)) / 60.0, 1) AS minutes_open,
       CASE WHEN p.status = 'UNKNOWN'   AND p.submitted_at < now() - INTERVAL '15 minutes' THEN 'ESCALATE'
            WHEN p.status = 'SUBMITTED' AND p.submitted_at < now() - INTERVAL '30 seconds' THEN 'CHECK_CSM_LINK'
            ELSE 'MONITOR' END AS action
FROM payment p
WHERE p.status IN ('SUBMITTED', 'UNKNOWN')
  AND p.submitted_at < now() - INTERVAL '30 seconds'
ORDER BY p.submitted_at;
end_to_end_id	status	amount	minutes_open	action
E2E-0005	UNKNOWN	800.00	30.0	ESCALATE
E2E-0006	SUBMITTED	60.00	0.8	CHECK_CSM_LINK
Q2. Transaction-level reconciliation for one settlement date: bank payments against CSM settled records, with the break classification from FR-16.
WITH bank AS (
  SELECT end_to_end_id, amount, currency, status,
         CASE WHEN status = 'ACCEPTED' THEN amount ELSE 0 END AS booked_amount
  FROM payment
  WHERE (status = 'ACCEPTED' AND settlement_date = :business_date)
     OR (status IN ('UNKNOWN', 'REJECTED')
         AND created_at::date BETWEEN :business_date - 1 AND :business_date + 1)
),
csm AS (
  SELECT end_to_end_id, amount, currency
  FROM csm_settlement_record
  WHERE csm_status = 'SETTLED' AND settlement_date = :business_date
),
matched AS (
  SELECT COALESCE(b.end_to_end_id, c.end_to_end_id) AS end_to_end_id,
         b.status AS bank_status, b.booked_amount, c.amount AS csm_amount,
         CASE
           WHEN b.end_to_end_id IS NULL                                 THEN 'B2_MISSING_AT_BANK'
           WHEN c.end_to_end_id IS NULL AND b.status = 'ACCEPTED'       THEN 'B1_MISSING_AT_CSM'
           WHEN c.end_to_end_id IS NOT NULL AND b.status <> 'ACCEPTED'  THEN 'B5_STATUS_MISMATCH'
           WHEN b.amount <> c.amount OR b.currency <> c.currency        THEN 'B3_AMOUNT_MISMATCH'
         END AS break_type
  FROM bank b
  FULL OUTER JOIN csm c ON c.end_to_end_id = b.end_to_end_id
)
SELECT end_to_end_id, break_type, bank_status, booked_amount, csm_amount,
       COALESCE(csm_amount, 0) - COALESCE(booked_amount, 0) AS amount_diff
FROM matched
WHERE break_type IS NOT NULL
ORDER BY break_type, end_to_end_id;
end_to_end_id	break_type	bank_status	booked_amount	csm_amount	amount_diff
E2E-0002	B1_MISSING_AT_CSM	ACCEPTED	75.50		-75.50
E2E-0011	B2_MISSING_AT_BANK			55.00	55.00
E2E-0004	B3_AMOUNT_MISMATCH	ACCEPTED	49.99	94.99	45.00
E2E-0005	B5_STATUS_MISMATCH	UNKNOWN	0.00	800.00	800.00
A payment that is REJECTED or still UNKNOWN with no CSM record is correctly not a break. B4 (duplicate at CSM) and B6 (timing difference) are raised by the reconciliation job, which counts CSM records per E2E id and compares consecutive cycles.
Q3. Duplicate debits: same account, payee, amount and reference within 120 seconds, both accepted, with no customer acknowledgement.
SELECT a.payment_id AS first_payment, b.payment_id AS second_payment,
       a.debtor_account_id, a.amount,
       b.created_at - a.created_at AS gap
FROM payment a
JOIN payment b
  ON  b.debtor_account_id  = a.debtor_account_id
  AND b.creditor_iban_hash = a.creditor_iban_hash
  AND b.amount             = a.amount
  AND COALESCE(b.reference, '') = COALESCE(a.reference, '')
  AND b.created_at > a.created_at
  AND b.created_at <= a.created_at + INTERVAL '120 seconds'
WHERE a.status = 'ACCEPTED' AND b.status = 'ACCEPTED'
  AND a.idempotency_key <> b.idempotency_key
  AND b.near_duplicate_ack = FALSE;
debtor_account_id	amount	gap	Reading
A-2008	80.00	45 seconds	A second 80.00 payment to the same payee with no acknowledgement. In production any row is a control failure
Q4. Daily ledger tie-out: movement on the CSM settlement account (1120) against the CSM statement.
WITH gl AS (
  SELECT SUM(CASE WHEN dr_cr = 'CR' THEN -amount ELSE amount END) AS gl_net_movement
  FROM gl_journal
  WHERE account_code = '1120' AND value_date = :business_date
),
stmt AS (
  SELECT closing_balance - opening_balance AS csm_net_movement
  FROM csm_statement
  WHERE statement_date = :business_date
)
SELECT gl.gl_net_movement, stmt.csm_net_movement,
       gl.gl_net_movement - stmt.csm_net_movement AS unexplained_difference,
       CASE WHEN gl.gl_net_movement = stmt.csm_net_movement THEN 'BALANCED' ELSE 'BLOCK_SIGN_OFF' END AS close_status
FROM gl CROSS JOIN stmt;
gl_net_movement	csm_net_movement	unexplained_difference	close_status
-720.49	-1544.99	824.50	BLOCK_SIGN_OFF
The four differences from Q2 add up to the Q4 gap: -75.50 + 55.00 + 45.00 + 800.00 = 824.50. The ledger gap is explained break by break, which is exactly what the close gate asks the Finance Controller to see before signing.
Q5. Journal integrity: every payment’s debits must equal its credits.
SELECT payment_id,
       SUM(CASE WHEN dr_cr = 'DR' THEN amount ELSE -amount END) AS imbalance
FROM gl_journal
WHERE value_date = :business_date
GROUP BY payment_id
HAVING SUM(CASE WHEN dr_cr = 'DR' THEN amount ELSE -amount END) <> 0;
Expected result: 0 rows, and any row is a priority incident. On the seed set it returns 0 rows. After inserting a one-sided DR of 10.00 for one payment, it returns that payment with imbalance 10.00, which proves the check catches the fault.
Q6. Break ageing and exposure: open breaks by age bucket.
SELECT break_type,
       COUNT(*) FILTER (WHERE now() - opened_at <= INTERVAL '24 hours')  AS age_0_24h,
       COUNT(*) FILTER (WHERE now() - opened_at >  INTERVAL '24 hours'
                          AND now() - opened_at <= INTERVAL '48 hours')  AS age_24_48h,
       COUNT(*) FILTER (WHERE now() - opened_at >  INTERVAL '48 hours')  AS age_over_48h,
       SUM(ABS(amount_diff))                                              AS gross_exposure
FROM recon_break
WHERE status <> 'RESOLVED'
GROUP BY break_type
ORDER BY age_over_48h DESC, gross_exposure DESC;
break_type	age_0_24h	age_24_48h	age_over_48h	gross_exposure
B1_MISSING_AT_CSM	0	0	1	75.50
B5_STATUS_MISMATCH	1	0	0	800.00
B2_MISSING_AT_BANK	1	1	0	67.00
B3_AMOUNT_MISMATCH	0	1	0	45.00
Operational metrics and how they are defined
Metric	Definition
Straight-through rate	Accepted payments with no manual touch, divided by payments submitted
UNKNOWN rate	Payments that entered UNKNOWN divided by payments submitted, per hour
Time to final status (p95)	95th percentile of final_at minus created_at for payments with a final status
Duplicate debit rate	Rows returned by Q3 per 100,000 submissions
First-pass match rate	Payments matched in the first reconciliation cycle divided by payments settled
Break ageing	Open breaks by age bucket and gross exposure (Q6)
Manual adjustment value	Sum of approved adjustments per day, by reason code
