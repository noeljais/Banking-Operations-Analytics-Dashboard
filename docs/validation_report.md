# Data validation report

The generator uses a fixed random seed (`42`) so the CSV files and workbook can be reproduced.

| Check | Result | Detail |
|---|---|---|
| Customer_ID uniqueness | PASS | 500 unique IDs for 500 rows |
| Account_ID uniqueness | PASS | 600 unique IDs for 600 rows |
| Transaction_ID uniqueness | PASS | 5000 unique IDs for 5000 rows |
| Request_ID uniqueness | PASS | 250 unique IDs for 250 rows |
| Product_Record_ID uniqueness | PASS | 300 unique IDs for 300 rows |
| Account customer links | PASS | Every account points to a valid customer |
| Transaction account links | PASS | Every transaction points to a valid account |
| Transaction customer consistency | PASS | Transaction customer matches account owner |
| Service request customer links | PASS | Every service request points to a valid customer |
| Non-negative account balances | PASS | Balances are floored at zero for a readable synthetic dataset |
| Resolution logic | PASS | Resolved records have a positive resolution duration |

## Modelling assumptions

- Transaction amounts are illustrative and are not tied to real customer behaviour.
- The branch-flow field is used to keep internal transfers out of deposit and withdrawal flow KPIs.
- The service target is an illustrative five-day calendar target.
- Account balances are synthetic balances derived from an opening amount plus completed credit and debit effects.
- Names are fictional combinations generated from small name lists.
