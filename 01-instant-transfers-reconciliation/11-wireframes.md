11. Wireframes
Low-fidelity screens annotated with the rules they enforce. In a delivery team I would draw these in Figma or Balsamiq. What matters here is the content, the states and the rule behind each element. All data is synthetic and IBANs are masked.
WF-1 Customer: review and confirm (mobile)
+---------------------------------------+
| <  Review transfer                    |
+---------------------------------------+
| To         Synthetic Payee One        |
| IBAN       IE23 **** **** 5678        |
| Amount     EUR 120.00                 |
| Reference  Rent Dec                   |
|                                       |
| [1] Name check: CLOSE MATCH           |
|     Holder: 'Synthetic Payee Ltd'     |
|     (o) Use this name  ( ) Keep mine  |
|                                       |
| [2] Arrives in seconds. No extra fee. |
|                                       |
| [ Confirm with Face ID ]        [3]   |
| Cancel                                |
+---------------------------------------+
• [1] The payee verification result appears before authorisation. NO_MATCH adds a warning and a tick-box acknowledgement that is stored with the payment (BR-04, FR-06).
• [2] Instant delivery and no extra fee are stated on the screen (BR-01).
• [3] The button disables after the first tap and shows progress. A repeat tap reuses the same idempotency key (BR-03, FR-03). The authentication is bound to amount and payee (FR-05).
WF-2 Customer: payment status in four states (mobile)
SENDING
+-----------------------------------+
| Sending...                        |
| EUR 120.00 to Synthetic Payee One |
| Usually takes a few seconds       |
+-----------------------------------+

SENT
+-----------------------------------+
| (tick)  Sent                      |
| EUR 120.00 to Synthetic Payee One |
| Today 09:00                       |
| [ Done ]                          |
+-----------------------------------+

DECLINED
+---------------------------------------------+
| (cross)  Not sent                           |
| The payee's account can't receive payments. |
| Nothing was taken from your account.        |
| [ Back to details ]                         |
+---------------------------------------------+

UNKNOWN
+-----------------------------------------+
| (clock)  We're confirming your payment  |
| Please don't send it again.             |
| EUR 120.00 is set aside in your balance |
| until we know. We'll notify you.  [4]   |
| [ View status ]                         |
+-----------------------------------------+
• [4] UNKNOWN shows the amount as set aside, says not to resend, and sends one push notification when the final status is known (BR-05, FR-12, FR-21). The declined text is the mapped message for the code and never shows a compliance reason (BR-07, FR-08). Status is always an icon plus words, never colour alone.
WF-3 Operations: break queue (desktop)
Break queue [5]   Filters: Type [All v]  Age [All v]  Owner [Me v]
+----------+--------------------+-----------+-----+--------------+-------+------------------+
| Break    | Type               | Amount    | Age | Escalated to | Owner | Status           |
+----------+--------------------+-----------+-----+--------------+-------+------------------+
| BRK-0412 | B5 Status mismatch | 800.00    | 4h  | -            | U-11  | Open             |
| BRK-0398 | B1 Missing at CSM  | -75.50    | 50h | Controller   | U-11  | Assigned         |
| BRK-0405 | B2 Missing at bank | 55.00     | 22h | -            | U-14  | Pending approval |
| BRK-0377 | B3 Amount mismatch | 12,400.00 | 1h  | Controller   | -     | Open             |
+----------+--------------------+-----------+-----+--------------+-------+------------------+
• [5] The age and escalation columns make SLA breaches visible. A break above €10,000 is escalated when it is created, which is why BRK-0377 shows the Controller after one hour. Rows filter by type, age, amount and owner (BR-11, FR-17).
WF-4 Operations: break detail and maker-checker approval (desktop)
BRK-0412   B5 Status mismatch   Status: Open
+-----------------------+---------------------+
| BANK                  | CSM                 |
+-----------------------+---------------------+
| E2E-0005              | E2E-0005            |
| UNKNOWN since 10:00   | SETTLED 2026-12-01  |
| EUR 800.00, hold kept | EUR 800.00          |
| IE23 **** **** 5678   | IE23 **** **** 5678 |
+-----------------------+---------------------+

+--------------------------------------------------+
| Maker panel  [6]                                 |
+--------------------------------------------------+
| Action    [ Confirm payment as ACCEPTED v ]      |
| Reason    [ B5_CONFIRM v ]                       |
| Evidence  [ Attach file ]                        |
| Journal preview: DR 2010 800.00 / CR 1120 800.00 |
| [ Submit for approval ]                          |
+--------------------------------------------------+

+-----------------------------------------------+
| Approver panel  [7]                           |
+-----------------------------------------------+
| Maker: U-11    Checker: U-22 (different user) |
| Amount 800.00 is within the checker limit     |
| [ Approve ]   [ Return ]                      |
| Approve is disabled for the maker             |
+-----------------------------------------------+
• [6] The maker can pick only allowed actions. A journal preview shows exactly what will post, and the reason code and evidence are mandatory (BR-09, FR-18).
• [7] Approve is disabled for the maker (PAY-4101) and refused above the checker’s limit (PAY-4102). Both people, the reason and the timestamps go to the audit trail (BR-08, FR-14).
Design notes. IBANs are masked on every screen, and unmasking needs a role and is logged (FR-15). Customer screens meet WCAG 2.1 AA. The queue and detail screens use the same break ids as the SQL in section 10, so a reviewer can follow one break from the query to the screen.
