# Loan Default Risk Analysis

---
## Business Problem 

A consumer lender gives loans to people with little or no credit history. About 8.07% of borrowers (24,825 of 307,511) had payment trouble. The lender carries two risks:
Lending to the wrong people causes losses.
Rejecting good people loses revenue.

**Goal:** Find which customer groups are riskier or safer

---
## Business Questions 

1. Which income, age, job and education groups default most?
2. Do customers with past loans default less than first-time borrowers?
3. Does loan size compared to income affect default?
4. Do late installment payments in the past warn of default now?
5. Are earlier refusals linked to default after later approval?

---
## Dataset Overview

link: 

- Raw data / Bronze Layer row counts (matched to source files):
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
     | applications | one loan by one customer. (307,511 rows, unique `SK_ID_CURR`) |
     | bureau | one outside load of one customer. One customer can have many rows. |
     | bureau_balance | one month of status for one outside loan. Many rows per outside loan. Many more per customer. |
     | installments_payments | one installment payment of one earlier loan. Many rows per earlier loan. |
     | previous_application | one earlier application at the bank. One customer can have many previous application. |

---
## Architecture

| Layer | Schema | What is holds |
| --- | --- | --- |
| Bronze | `bronze` | Raw CSVs loaded as text. Nothing changed. Duplicates kept. |
| Silver | `silver` | Typed, cleaned data. Detail tables rolled up to one row per customer. |
| Gold |  `gold` | Star schema: 1 fact table + 11 small dimensions. This layer is ready for Power BI. |

**Rules:**
- All cleaning is done in SQL. Power Query was not used for transformation.
- Bronze columns are all `VARCHAR`, so a bad value cannot fail the load. Casting happens in silver.
- Every rollup was validated in SQL.

---
## Data Cleaning

### *Cleaning Rules:*

| Issue | Rows | Fix | Reason | 
| --- | --- | --- | --- |
| `DAYS_EMPLOYED = 365243` placeholder | 55,374 |	Set to NULL, add `no_employment_flag` |	Not a real value. Flag kept because the group has its own default pattern. |
| Same placeholder is not only pensioners | 55,352 pensioners & 22 unemployed | Flag named `no_employment_flag`, not "pensioner" |	10 pensioners have a real employment value. |
| `XNA` in gender | 4 | NULL | Missing. |
| `XNA` in organization type | NULL | Missing. |	
| Empty text cells | many | `NULLIF(col,'')` before every cast |	`TRY_CAST('' AS INT)` returns 0, not NULL. |
| Negative days (days before application) |	all `DAYS_*`	Converted to positive age/years |	Easier to read. |
| `365243` in previous_application date columns |	5 columns | NULL; drawing placeholder kept as a flag | Mostly means "never happened" (56% of rows for first drawing). |
| `XAP` / `XNA` in status, reject reason, client type | various | NULL | Not applicable or unknown. |
| Negative bureau debt |	8,418 | Kept raw, flagged, counted as 0 in the ratio |	Probably overpayment. |
| Empty bureau debt | 257,669 | Kept NULL | Unknown, not zero. |
| Split installment payments |	653,483 rows merged	| Sum payments, max due amount, per installment | Prevents false underpayment. |
| Unpaid installments | 2,905 | Excluded from lateness	| No payment date. |

### *Columns dropped:*

- 47 building columns (`_AVG`, `_MODE`, `_MEDI`) and 5 related housing columns: 50% to 70% empty, each measure repeated 3 times, not tied to any business question. The rule is mostly empty AND duplicated AND not linked to a question, not a percentage cut-off alone.
- `EXT_SOURCE_*`: external scores that behave like model inputs. Not used. (`ext_score_2` stays in silver only for reference.)
- `NAME_CASH_LOAN_PURPOSE`: about 96% unknown (`XAP`/`XNA`).
- Date, currency, annuity and prolong columns in bureau, and about 20 columns in previous_application: serve none of the 5 questions.
- `OWN_CAR_AGE` (66% empty): NULL means "owns no car", so it was not filled or treated as missing.

---
## Validation

| Check | Result |
| --- | --- |
| Customers, unique IDs, defaulters (silver, gold) | 307,511 , 307,511 , 24,825 |0
| Default rate after every join | 8.07% ( this check proves that no row is multiplied) |
| `prev_summary`: rolled-up vs direct count | equal |
| `bureau_summary`: 1,465,325 loans rolled-up vs direct | equal |
| Late months rolled-up vs direct | 221,314 both |
| Installments: payment total, bronze vs silver | 234,482,890,293.03 both |
| Installments: source rows conserved | 13,605,401 |
| Installments: paid count rolled-up vs direct | 11,024,044 both |
| NULL keys in fact table | 0 |

---
## Data Model (Gold Layer)
Fact table `fact_loan_application`: one row per loan application (`SK_ID_CURR`), 307,511 rows.
- Keys: `customer_id` plus 11 dimension keys.
- Numbers: `target_col`, `income`, `loan_amount`, `annuity`, `goods_price`, `credit_income_ratio`, `age_years`, `years_employed`, `prev_app_count`, `prev_refused_pct`, `outside_loan_count`, `debt_to_credit_ratio`, `late_months_count`, `paid_installments_count`, `late_pct`, `avg_days_late`, `max_days_late`.
- NULLs are kept as `NULL`. Unknown is never turned into 0.

- **Dimensions:**
   | Dimension	| Rows | Note |
   | --- | --- | --- |
   | dim_age_band | 6 | 20-24 to 65+ |
   | dim_income_band | 4 | kept 4 bands |
   | dim_contract_type |	2 | Cash, Revolving |
   | dim_education	| 5 |	
   | dim_income_group | 5 | Student, Businessman, Unemployed, Maternity leave merged as "Other" (55 customers) |
   | dim_occupation | 17 | Occupations under 1,000 customers merged as "Other occupations" (1,840). Blank occupation = "Not stated" (mostly pensioners). |
   | dim_prev_history | 3 |	No history, Never refused, Ever refused. | 
   | dim_bureau_history | 4 | No bureau loans, Loans with no monthly records, Loans never late, Loans with late months |
   | dim_overdue_status | 3 |	No bureau loans, Not overdue, Overdue elsewhere. |
   | dim_payment_behavior | 13 | 4 late groups × 3 base sizes + No payment history. | 
   | dim_loan_burden | 5 | Loan ÷ income: under 2x to 6x+ |

- Summary table numbers sit in the fact table. Their labels sits in small dimensions.
- No date dimensions are there because data does not have dates.

---
## Power BI Dashboard

- Gold tables imported in Power BI, cleaning and transformation was done in SQL & no Power Query transformation was applied.
- 11 one-to0many relationships with single direction.

Star Schema Diagram -


| Page | Purpose |
| --- | --- |
| 1. Overview | Customers, defaulters, default rate, average loan. Default by contract type and age band. |
| 2. Who defaults? | Occupation, income band, loan burden. |
| 3. History & Loan status | Late group × base size matrix, previous history, overdue status. |
| 4. Recommendations | Action table, share of defaulters by late group. |

Key Measures:
```dax
Customers           = COUNTROWS ( fact_loan_application )
Defaulters          = SUM ( fact_loan_application[target] )
Default Rate        = DIVIDE ( [Defaulters], [Customers] )
Share of Defaulters = DIVIDE ( [Defaulters], CALCULATE ( [Defaulters], ALLSELECTED () ) )
```



---
## Findings 

1. Late Payments
-  | Group | Customers |	Default rate |
   | --- | --- | --- |
   | Never late | 136,636 | 6.80% |
   | Up to 25%	| 124,281 | 8.68% |
   | 25-50% | 24,031 | 11.49% |
   | Over 50%	| 6,687 |	15.43% |
   
-  | Group | Base Sie | Customers | Defaulters | Default Rate |
   | --- | --- | --- | --- | --- |
   | No payment history | n/a | 15876 |	950 | 5.98% |
   | Never late | under 10 | 39836 | 3226 | 8.10% |
   | Never late | 10-29 | 68133 | 4638 | 6.81% |
   | Never late | 30+ | 28667	| 1428 | 4.980% |
   | Up to 25% | under 10 | 4711 |	606 | 12.86% |
   | Up to 25% | 10-29 | 38851 | 3890 | 10.01% |
   | Up to 25% | 30+ | 80719 | 6295 | 7.80% |
   | 25-50% | under 10 |	2295 | 368 | 16.03% |
   | 25-50% | 10-29	| 11174 | 1366	| 12.22% |
   | 25-50% | 30+ |	10562 | 1026 | 9.71% |
   | Over 50% | under 10 | 1135 | 198 |	17.44% |
   | Over 50% | 10-29 |	4013 | 641 | 15.97% |
   | Over 50% | 30+ | 1539 | 193 | 12.54% | 

 - 

2. Past History
- | Group | Customers | Defaulters | Default Rate |
  | --- | --- | --- | --- |
  | Ever refused | 100294 | 10352 | 10.32% |
  | Never refused | 190763 | 13493 | 7.07% |
  | No history	| 16454 | 980 | 5.96% |

- | Group | Customers | Defaulters | Default Rate |
  | --- | --- | --- | --- |
  | No bureau loans | 44020 | 4457 | 10.12% 
  | Loans, late months | 31052 | 3092 | 9.96% |
  | Loans, no monthly records | 171260 | 12858 | 7.51% |
  | Loans, never late | 61179 | 4418 | 7.22% |

3. Customer Profile



4. Loan Size vs Income


---
## Recommendations
