# Paisabazaar Dataset — Data Dictionary

This document details the schema of the **Paisabazaar Credit Risk and Banking Fraud Dataset** utilized in `Powerbi Project paisabazaar.pbix`. The underlying dataset models retail banking credit applicants, borrowing behavior, repayment patterns, credit utilization, and default/fraud indicators across 100,000 application records and 12,500 distinct customers.

---

## 1. Raw Source Attributes (28 Columns)

| Field Name | Storage Type | Power Query Type | Business Description | Example Value |
| :--- | :--- | :--- | :--- | :--- |
| `ID` | Integer | `Int64.Type` | Unique record identifier for each application transaction | `5634` |
| `Customer_ID` | Integer | `Int64.Type` | Unique identification number assigned to a customer entity | `3392` |
| `Month` | Integer | `Int64.Type` | Calendar month index of the snapshot observation (1 through 8) | `1` (January) |
| `Name` | Text | `type text` | Applicant name (sanitized/masked in public repository samples) | `Anonymized Customer` |
| `Age` | Float/Int | `Int64.Type` | Customer age in years | `23` |
| `SSN` | Text/Int | `Int64.Type` | Social Security Number / National Identity identifier (sanitized) | `XXX-XX-XXXX` |
| `Occupation` | Text | `type text` | Primary employment or professional title | `Scientist`, `Lawyer`, `Engineer` |
| `Annual_Income` | Decimal | `type number` | Total declared annual income of the applicant in standard currency | `19114.12` |
| `Monthly_Inhand_Salary`| Decimal | `type number` | Net monthly take-home salary after deductions | `1824.84` |
| `Num_Bank_Accounts` | Integer | `Int64.Type` | Total number of deposit/savings accounts held by customer | `3` |
| `Num_Credit_Card` | Integer | `Int64.Type` | Total number of active credit cards held | `4` |
| `Interest_Rate` | Integer | `Int64.Type` | Annualized percentage rate applicable to active borrowings | `3` |
| `Num_of_Loan` | Integer | `Int64.Type` | Number of distinct active loan facilities | `4` |
| `Type_of_Loan` | Text | `type text` | Comma-delimited list of loan products currently held | `Auto Loan, Personal Loan` |
| `Delay_from_due_date` | Integer | `Int64.Type` | Cumulative days past due date for current billing cycle | `3` |
| `Num_of_Delayed_Payment`| Integer| `Int64.Type` | Total count of missed or delayed payments across credit facilities | `7` |
| `Changed_Credit_Limit`| Decimal | `type number` | Net percentage change or delta in total credit limit granted | `11.27` |
| `Num_Credit_Inquiries` | Integer | `Int64.Type` | Total hard credit inquiry count recorded within recent review window | `4` |
| `Credit_Mix` | Text | `type text` | Rating of borrower's mix of secured vs. unsecured credit products | `Good`, `Standard`, `Bad` |
| `Outstanding_Debt` | Decimal | `type number` | Total aggregate outstanding debt principal balance | `809.98` |
| `Credit_Utilization_Ratio` | Decimal | `type number` | Percentage of total credit card limit actively drawn | `26.82` |
| `Credit_History_Age` | Integer | `Int64.Type` | Age of credit footprint in months | `265` |
| `Payment_of_Min_Amount`| Text | `type text` | Indicator whether borrower only paid minimum amount due (`Yes`/`No`) | `No` |
| `Total_EMI_per_month` | Decimal | `type number` | Total monthly Equated Monthly Installment obligations across all loans | `49.57` |
| `Amount_invested_monthly` | Decimal | `type number`| Declared monthly allocation to investment/savings assets | `21.47` |
| `Payment_Behaviour` | Text | `type text` | Behavioral segment describing transaction frequency and ticket size | `High_spent_Small_value_payments` |
| `Monthly_Balance` | Decimal | `type number` | Average remaining account balance at close of month | `312.49` |
| `Credit_Score` | Text | `type text` | Credit rating tier assigned to the profile | `Good`, `Standard`, `Poor` |

---

## 2. Power Query Derived Columns (ETL Layer)

These columns are created upstream in the Power Query M transformation pipeline before loading to the Tabular Model:

| Column Name | M Transformation Logic | Resulting Categories |
| :--- | :--- | :--- |
| `Income_group` | Conditional bracket evaluation on `[Annual_Income]` | `Low(<25K)`<br>`lower_Middle(25K-50K)`<br>`Middle(50K-100K)`<br>`Upper_Middle(100K-200K)`<br>`High(>200K)` |
| `Age_Group` | Conditional bracket evaluation on `[Age]` | `18-25`<br>`26-35`<br>`36-50`<br>`50-100` |
| `Utilization_Class`| Conditional bracket on `[Credit_Utilization_Ratio]` | `Low(<30)`<br>`Medium(31-70%)`<br>`High(>70%)` |
| `Custom` | Ordinal score ranking based on `[Credit_Score]` | `Poor` $\rightarrow 1$<br>`Standard` $\rightarrow 2$<br>`Good` $\rightarrow 3$<br>Else $\rightarrow 4$ |

---

## 3. Tabular Model Calculated Columns (DAX Layer)

These columns are calculated directly within the Analysis Services engine:

| Column Name | DAX Expression | Business Context |
| :--- | :--- | :--- |
| `Fraud_Flag` | `VAR utilhigh = IF('paisabazaar data set'[Credit_Utilization_Ratio]>80,1,0)`<br>`VAR HighDelays = IF('paisabazaar data set'[Num_of_Delayed_Payment]>=3,1,0)`<br>`VAR ManyLoans = IF('paisabazaar data set'[Num_of_Loan]>=4,1,0)`<br>`VAR LowScore = IF('paisabazaar data set'[Credit_Score]="Poor",1,0)`<br>`Return IF(utilhigh + HighDelays + ManyLoans + LowScore>=2,1,0)` | Multi-factor risk flag assigned when an applicant satisfies 2 or more high-risk financial distress criteria. |
| `Month_Name` | `FORMAT(DATE(2025, 'paisabazaar data set'[Month], 1), "MMM")` | Abbreviated 3-letter month string for time-series trend analysis (e.g., `Jan`, `Feb`, `Mar`). |
