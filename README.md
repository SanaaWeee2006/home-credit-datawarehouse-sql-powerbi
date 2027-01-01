# Loan Default Risk Analysis

A project on SQL Server and Power BI. It uses a medallion architecture datawarehouse (bronze, silver and gold layer), a star schema, and a 4-page dashboard. The data has more than 44 million rows across 5 tables.
---
## Business Problem 

A consumer lender gives loans to people with little or no credit history. About 8.07% of borrowers. had payment trouble. \
The lender carries two risks:
- Lending to the wrong people causes losses.
- Rejecting good people loses revenue.

**Goal:** Find which customer groups are riskier or safer.

---
## Business Questions 

1. Which income, age, job and education groups default most?
2. Do customers with past loans default less than first-time borrowers?
3. Does loan size compared to income affect default?
4. Do late installment payments in the past warn of default now?
5. Are earlier refusals linked to default after later approval?

---
## Dataset Overview

link: https://www.kaggle.com/competitions/home-credit-default-risk/data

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
     | applications | one loan by one customer. (3,07,511 rows, unique `SK_ID_CURR`) |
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
| `XNA` in organization type | many | NULL | Missing. |	
| Empty text cells | many | `NULLIF(col,'')` before every cast |	`TRY_CAST('' AS INT)` returns 0, not NULL. |
| Negative days (days before application) |	all `DAYS_*`	Converted to positive age/years |	Easier to read. |
| `365243` in previous_application date columns |	5 columns | NULL; drawing placeholder kept as a flag | Mostly means "never happened" (56% of rows for first drawing). |
| `XAP` / `XNA` in status, reject reason, client type | various | NULL | Not applicable or unknown. |
| Negative bureau debt |	8,418 | Kept raw, flagged, counted as 0 in the ratio |	Probably overpayment. |
| Empty bureau debt | 2,57,669 | Kept NULL | Unknown, not zero. |
| Split installment payments | 6,53,483 rows merged	| Sum payments, max due amount, per installment | Prevents false underpayment. |
| Unpaid installments | 2,905 | Excluded from lateness	| No payment date. |

### *Columns dropped:*

- 47 building columns (`_AVG`, `_MODE`, `_MEDI`) and 5 related housing columns: 50% to 70% empty, each measure repeated 3 times, not tied to any business question. The rule is mostly empty AND duplicated AND not linked to a question.
- `EXT_SOURCE_*`: external scores that behave like model inputs. Not used. (`ext_score_2` stays in silver only for reference.)
- `NAME_CASH_LOAN_PURPOSE`: about 96% unknown (`XAP`/`XNA`).
- Date, currency, annuity and prolong columns in bureau, and about 20 columns in previous_application: serve none of the 5 questions.
- `OWN_CAR_AGE` (66% empty): NULL means "owns no car", so it was not filled or treated as missing.

---
## Validation

| Check | Result |
| --- | --- |
| Customers, unique IDs, defaulters (silver, gold) | 3,07,511 / 3,07,511 / 24,825 | 
| Default rate after every join | 8.07% ( this check proves that no row is multiplied) |
| `prev_summary`: rolled-up vs direct count | equal |
| `bureau_summary`: 1,465,325 loans rolled-up vs direct | equal |
| Late months rolled-up vs direct | 221,314 both |
| Installments: payment total, bronze vs silver | 234482890293.03 both |
| Installments: source rows conserved | 1,36,05,401 |
| Installments: paid count rolled-up vs direct | 1,10,24,044 both |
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

Star Schema Diagram -
![Star Schema](power_bi/0_star_schema_data_model.png)

---
## Power BI Dashboard

- Gold tables imported in Power BI, cleaning and transformation was done in SQL & no Power Query transformation was applied.
- 11 one-to0many relationships with single direction.

![overview](power_bi/1_overview.png) 

![defaulters](power_bi/2_defaulters.png)

![history & status](power_bi/3_history_&_status.png)

![recommendations](power_bi/4_recommendations.png)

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
Avg Loan Amount     = AVERAGE(fact_loan_application[loan_amount])
```

---
## Findings 

1. **Late Payments (Q4)**
   
   | How often the customer paid late | Customers |	Default rate |
   | --- | --- | --- |
   | Never late | 1,36,636 | 6.80% |
   | Up to 25%	| 1,24,281 | 8.68% |
   | 25-50% | 24,031 | 11.49% |
   | Over 50%	| 6,687 |	15.43% |

   - The more often a customer paid late, the higher the default rate. The worst group defaults about 2.3 times more than the never-late group.
   - This holds for short, medium and long payment histories. So it is not a small-sample effect.
   
   | Group | Base Sie | Customers | Defaulters | Default Rate |
   | --- | --- | --- | --- | --- |
   | No payment history | n/a | 15,876 | 950 | 5.98% |
   | Never late | under 10 | 39,836 | 3,226 | 8.10% |
   | Never late | 10-29 | 68,133 | 4,638 | 6.81% |
   | Never late | 30+ | 28,667	| 1,428 | 4.980% |
   | Up to 25% | under 10 | 4,711 | 606 | 12.86% |
   | Up to 25% | 10-29 | 38,851 | 3,890 | 10.01% |
   | Up to 25% | 30+ | 80,719 | 6,295 | 7.80% |
   | 25-50% | under 10 |	2,295 | 368 | 16.03% |
   | 25-50% | 10-29	| 11,174 | 1,366	| 12.22% |
   | 25-50% | 30+ |	10,562 | 1,026 | 9.71% |
   | Over 50% | under 10 | 1,135 | 198 |	17.44% |
   | Over 50% | 10-29 |	4,013 | 641 | 15.97% |
   | Over 50% | 30+ | 1,539 | 193 | 12.54% | 

   - **A short clean record does not mean safe.** Customers who were never late but have under 10 installments default at 8.10%, the same as average.
   - Never late with 30 or more installments is safer: 4.98% (28,667 customers).
   -  **Lateness alone does not catch most defaulters.** About 37% of all defaulters were never late. 

---
2. **Past History: (Q2)**
   
  | Group | Customers | Defaulters | Default Rate |
  | --- | --- | --- | --- |
  | Ever refused | 1,00,294 | 10,352 | 10.32% |
  | Never refused | 1,90,763 | 13,493 | 7.07% |
  | No history	| 16,454 | 980 | 5.96% |

  - **First-time borrowers** (no earlier application at this lender): 16,454 customers, default rate 5.96%. This is the lowest of the three history groups.
  - **Refused before, approved later:** 1,00,294 customers, default rate 10.32%.
  - **Never refused:** 1,90,763 customers, default rate 7.07%.
- The gap between refused and never refused stays at about 4 points even when I compare customers with the same number of earlier applications. It also stays at about 2 to 4 points for cash loans inside each age band.

  | Group | Customers | Defaulters | Default Rate |
  | --- | --- | --- | --- |
  | No bureau loans | 44,020 | 4,457 | 10.12% 
  | Loans, late months | 31,052 | 3,092 | 9.96% |
  | Loans, no monthly records | 1,71,260 | 12858 | 7.51% |
  | Loans, never late | 61,179 | 4,418 | 7.22% |

  - No bureau history (44,020 customers) and bureau history with late months (31,052 customers) both default at about 10%.

  | Group | Customers | Defaulters | Default Rate |
  | --- | --- | --- | --- |
  | Overdue elsewhere | 3,397	| 540 | 15.90% | 
  | No bureau loans | 44,020 | 4457 | 10.12% |	
  | Not overdue | 2,60,094 | 19828 | 7.62% |

  - **Overdue on a loan from another lender:** 3,397 customers, default rate 15.90%, against 7.62% for those not overdue. This is the biggest gap I found, but it covers only 1.1% of customers.

---
3. **Customer Profile: (Q1)**
   
  | Group | Customers | Defaulters | Default Rate | Share of Defaulters |
  | --- | --- | --- | --- | --- |
  | Low-skill Laborers |	2,093 | 359 | 17.15% | 1.45% |
  | Drivers | 18,603 | 2,107	| 11.33% | 8.49% |
  | Waiters/barmen staff	| 1,348 |	152 | 11.28% |	0.61% |
  | Security staff | 6,721 | 722 | 10.74% | 2.91% |
  | Laborers |	55,186 | 5,838	| 10.58% | 23.52% |
  | Cooking staff |	5,946 | 621 | 10.44% | 2.50% |
  | Sales staff | 32,102 | 3,092 |	9.63% | 12.46% |
  | Cleaning staff | 4,653 | 447 |	9.61% | 1.80% |
  | Secretaries | 1,305 | 92 | 7.05% | 0.37% |
  | Other occupations | 1,840 | 129 | 7.01% | 0.52% |
  | Medicine staff | 8,537 | 572 | 6.70% | 2.30% |
  | Private service staff | 2,652 |	175 | 6.60% | 0.70% |
  | Not stated	| 96,391 | 6,278 | 6.51% | 25.29% |
  | Core staff	| 27,570 | 1,738 | 6.30% | 7.00% | 
  | Managers |	21,371 | 1,328 | 6.21% | 5.35% |
  | High skill tech staff | 11,380 | 701 | 6.16% | 2.82% |
  | Accountants | 9813 | 474 | 4.83% | 1.91% |

  - **Job:** Low-skill Laborers default at 17.15% (2,093 customers). Drivers 11.33% (18,603). Accountants only 4.83% (9,813). This is the widest gap of all profile variables, about 12 points.

  | Income Band | Customers | Defaulters | Default Rate | Share of Defaulters |
  | --- | --- | --- | --- | --- |
  | Mid (100k-200k)	| 1,55,898 | 13,326 | 8.55% |	53.68% |
  | Low (<100k) | 63,698 | 5,225 | 8.20% | 21.05% |
  | High (200k-300k) | 65,176 | 4,921 |	7.55% | 19.82% |
  | Very high (300k+) | 22,739 | 1,353 | 5.95% | 5.45% |

  - **Income:** customers earning 300k or more default at 5.95% (22,739 customers).
  - Below 200k the income level makes almost no difference (about 8.2% to 8.6%).

  | Education Group | Customers | Defaulters | Default Rate | 
  | --- | --- | --- | --- |
  | Lower secondary	| 3,816 | 417 | 10.93% |
  | Secondary / secondary special | 2,18,391	| 19,524	| 8.94% |
  | Incomplete higher | 10,277 | 872 | 8.48% |
  | Higher education | 74,863 | 4,009 | 5.36% |
  | Academic degree	| 164 | 3	| 1.83% |

  - **Education:** higher education 5.36% (74,863 customers) against secondary education 8.94% (2,18,391).
   
  - | Age Band | Customers | Default Rate | 
    | --- | --- | --- |
    | 20-24 | 11,993	| 12.35% |
    | 25-34 | 72,267 | 10.68% |
    | 35-44 | 84,310	| 8.40% |
    | 45-54 | 70,109 | 7.06% |
    | 55-64 | 60,672 | 5.41% |
    | 65+ | 8,160 | 3.74% | 

  - **Age:** younger customers default more. Example: cash-loan customers aged 20-24 who were never refused default at 13.29%.

---
4. **Loan Size vs Contract: (Q3)**
    
- | Contract ype | Loan Size | Customers | Defaulters | Default Rate | 
  | --- | --- | --- | --- | --- |
  | Cash loans	| 2-3x | 55,191 | 5,147 | 9.33% |
  | Cash loans	| 3-4x | 46,272 | 4,313 | 9.32% |
  | Cash loans	| 4-6x | 63,016 | 5,204 | 8.26% |
  | Cash loans	| 6x+ | 55,883	| 4,052 |	7.25% |
  | Cash loans	| Under 2x | 57,870	| 4,505 |	7.78% |
  | Revolving loans	| 2-3x | 10,974 | 600 |	5.47% |
  | Revolving loans	| 3-4x | 4,603	| 202 |	4.39% |
  | Revolving loans	| 4-6x | 825 | 34 |	4.12% |
  | Revolving loans	| 6x+ | 259 | 5 | 1.93% |
  | Revolving loans	| Under 2x | 12,618	| 763 | 6.05% |

  - Cash loans rise from 7.78% (under 2x) to about 9.3% (2-4x), then fall to 7.25% (6x+). Revolving loans fall steadily but the high bands are under 1,000 customers.

---
## Recommendations

| Group | Customers | Default rate | Share of all defaulters | Action |
|---|---|---|---|---|
| Late on more than 50% of installments | 6,687 | 15.43% | 4.16% | Tighter terms or manual review | 
| Overdue on a loan elsewhere | 3,397 | 15.90% | 2.18% | Review before approval | 
| Low-skill Laborers | 2,093 | 17.15% | 1.45% | Manual review | 
| Refused earlier, approved now | 1,00,294 | 10.32% | 41.70% | Extra checks, but do not reject | 
| Never late, 30+ installments | 28,667 | 4.98% | 5.75% | Faster approval, with a limit on amount | 
| Income of 300k or more | 22,739 | 5.95% | 5.45% | No rule change | 

- **Review, do not reject.** A default rate of 15% to 17% means most customers in that group still repay. The data has no cost figures, so we cannot say that rejection would pay off.
- **Do not reject people only because they paid late.** About 37% of defaulters were never late. Such a rule would miss many defaulters and hit many good customers.
- **Be careful with "safe" groups.** We can only see customers who were approved. We cannot see people who were refused and never approved. So "approve more" is not proven. "Faster approval with a limit" is the safe version.
- **Do not trust a short clean record.** Never late with under 10 installments defaults at the average rate.
- **No single rule catches most defaulters.** The three riskiest small groups hold only about 7.8% of defaulters together (4.16% + 2.18% + 1.45%). These rules help sort risk, but they are not enough alone.

---
## Tools

SQL Server, Power BI Desktop, DAX.

---
## Repository structure

```
/scripts        (sql scripts for bronze, silver, gold layer)
/powerbi        (.pbix file & dashboard screenshots & data model)
/analysis       (questions & answers)
README.md
```

---
*Author: [Sana Perween] · [LinkedIn](www.linkedin.com/in/30sana) · [Email](per.sana.21@gmail.com)*
