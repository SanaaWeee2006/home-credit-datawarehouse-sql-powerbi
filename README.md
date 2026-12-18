# home-credit-datawarehouse-sql-powerbi
---
## Business Problem 

---
## Dataset Overview

link: 

- Raw data:

     | tables | rows | columns |
     | --- | --- | --- |
     | applications | 3,07,511 | 122 |
     | bureau | 17,16,428 | 17 |
     | bureau_balance | 2,72,99,925 | 3 |
     | installments_payments | 1,36,05,401 | 8|
     | previous_application | 16,70,214 | 37 |

  - Data Grain:
     | tables | One row represents |
     | --- | --- |
     | applications | One row represents one loan by one customer. (Unique ID for each customer) |
     | bureau | One row represents one outside load of one customer. One customer can have many rows. |
     | bureau_balance | One row represents one month of status for one outside loan. Many rows per outside loan. Many more per customer. |
     | installments_payments | One row represents one installment payment of one earlier loan. Many rows per earlier loan. |
     | previous_application | One row represents one earlier application at the bank. One customer can have many previous application. |
