# Data Model & DAX Calculations Documentation

This document outlines the tabular data model architecture and complete DAX measure catalogue powering `Powerbi Project paisabazaar.pbix`.

All measures and calculated column logic documented below were extracted directly via Tabular Model DMVs (`$SYSTEM.TMSCHEMA_MEASURES`, `$SYSTEM.TMSCHEMA_COLUMNS`) from the running Analysis Services instance (`localhost:55097`, Database ID `6c7d3431-1729-4901-b865-0064a01238c0`).

---

## 1. Tabular Model Architecture

The report employs a denormalized dimensional analytical model built on a single high-performance tabular table containing 100,000 transactions and 12,500 unique retail banking customers across an 8-month snapshot cycle.

```mermaid
classDiagram
    class Paisabazaar_Data_Mart {
        +Int64 ID
        +Int64 Customer_ID
        +Int64 Month
        +String Name
        +Int64 Age
        +Int64 SSN
        +String Occupation
        +Double Annual_Income
        +Double Monthly_Inhand_Salary
        +Int64 Num_Bank_Accounts
        +Int64 Num_Credit_Card
        +Int64 Interest_Rate
        +Int64 Num_of_Loan
        +String Type_of_Loan
        +Int64 Delay_from_due_date
        +Int64 Num_of_Delayed_Payment
        +Double Changed_Credit_Limit
        +Int64 Num_Credit_Inquiries
        +String Credit_Mix
        +Double Outstanding_Debt
        +Double Credit_Utilization_Ratio
        +Int64 Credit_History_Age
        +String Payment_of_Min_Amount
        +Double Total_EMI_per_month
        +Double Amount_invested_monthly
        +String Payment_Behaviour
        +Double Monthly_Balance
        +String Credit_Score
        +String Income_group (M Derived)
        +String Age_Group (M Derived)
        +String Utilization_Class (M Derived)
        +Int64 Custom (M Derived)
        +Int64 Fraud_Flag (DAX Column)
        +String Month_Name (DAX Column)
    }
```

---

## 2. Calculated Columns

### 2.1 `Fraud_Flag` (Composite Risk Indicator)
Identifies high-risk/potential fraud credit profiles using a 4-variable scoring heuristic. If an applicant exhibits at least 2 of the 4 adverse credit stress markers, they are flagged as high risk (`1`):

```dax
Fraud_Flag = 
VAR utilhigh = IF('paisabazaar data set'[Credit_Utilization_Ratio] > 80, 1, 0)
VAR HighDelays = IF('paisabazaar data set'[Num_of_Delayed_Payment] >= 3, 1, 0)
VAR ManyLoans = IF('paisabazaar data set'[Num_of_Loan] >= 4, 1, 0)
VAR LowScore = IF('paisabazaar data set'[Credit_Score] = "Poor", 1, 0)
RETURN
IF(utilhigh + HighDelays + ManyLoans + LowScore >= 2, 1, 0)
```

* **Condition 1 (Over-leveraged Credit Line):** `Credit_Utilization_Ratio > 80%`
* **Condition 2 (Persistent Delinquency):** Missed payments $\ge 3$
* **Condition 3 (High Loan Stack):** Active loan accounts $\ge 4$
* **Condition 4 (Subprime Score):** Credit rating is explicitly `"Poor"`
* **Outcome:** Triggers `1` if $\sum \ge 2$, else `0`.

### 2.2 `Month_Name` (Chronological Text Label)
Translates the numerical month index (`1` to `8`) into a standard 3-character month abbreviation:

```dax
Month_Name = 
FORMAT(
    DATE(2025, 'paisabazaar data set'[Month], 1),
    "MMM"
)
```

---

## 3. DAX Measures Catalogue

### 3.1 Primary Executive KPIs

#### `Total_Customer`
Calculates the count of distinct customer entities evaluated by the credit platform.
```dax
Total_Customer = DISTINCTCOUNT('paisabazaar data set'[Customer_ID])
```
* **Evaluated Baseline Value:** `12,500` (Displayed on Card as `13K`)

#### `Total_Application`
Counts the total application records submitted across all months.
```dax
Total_Application = COUNTROWS('paisabazaar data set')
```
* **Evaluated Baseline Value:** `100,000` (Displayed on Card as `100K`)

#### `High_Risk_count`
Counts records exceeding the risk threshold (`Fraud_Flag > 0.7`).
```dax
High_Risk_count = CALCULATE(COUNTROWS('paisabazaar data set'), 'paisabazaar data set'[Fraud_Flag] > 0.7)
```
* **Evaluated Baseline Value:** `54,049` (Displayed on Card as `54K`)

#### `Fraud Rate %`
Computes the percentage of applications classified as high risk over total applications.
```dax
Fraud Rate % = 
DIVIDE([High_Risk_count], [Total_Application], 0)
```
* **Evaluated Baseline Value:** `54.049%` (Displayed on Card as `54.0%`)

#### `Avg_Annual_Income`
Averages declared annual earnings across borrower applications.
```dax
Avg_Annual_Income = AVERAGE('paisabazaar data set'[Annual_Income])
```
* **Evaluated Baseline Value:** `$50,505.12` (Displayed on Card as `50.51K`)

#### `Avg_Outstanding_Debt`
Computes average outstanding debt principal.
```dax
Avg_Outstanding_Debt = AVERAGE('paisabazaar data set'[Outstanding_Debt])
```
* **Evaluated Baseline Value:** `$1,426.22` (Displayed on Card as `1.43K`)

---

### 3.2 Supplementary & Visual Measures

#### `Total_High_Risk`
Strict flag filter used in time-series visuals (`Total High Risk by Month`).
```dax
Total_High_Risk = CALCULATE(COUNTROWS('paisabazaar data set'), 'paisabazaar data set'[Fraud_Flag] = 1)
```

#### `Fraud_Rate`
Alternate formulation for total high-risk division.
```dax
Fraud_Rate = DIVIDE([Total_High_Risk], [Total_Application], 0)
```

#### `EMI_Burden`
Evaluates aggregate debt service burden by dividing total monthly EMI payments by monthly in-hand salary. Used in the `EMI by Credit Score` clustered column chart.
```dax
EMI_Burden = DIVIDE(SUM('paisabazaar data set'[Total_EMI_per_month]), SUM('paisabazaar data set'[Monthly_Inhand_Salary]))
```

#### `Debt_to_Income_Ratio`
Ratio of outstanding debt counts to income declarations.
```dax
Debt_to_Income_Ratio = DIVIDE(COUNT('paisabazaar data set'[Outstanding_Debt]), COUNT('paisabazaar data set'[Annual_Income]))
```

#### `Avg_EMI`
Average monthly installment obligation per applicant.
```dax
Avg_EMI = AVERAGE('paisabazaar data set'[Total_EMI_per_month])
```
* **Evaluated Baseline Value:** `$107.70`

#### `Avg_Utilization`
Average credit card line draw percentage.
```dax
Avg_Utilization = AVERAGE('paisabazaar data set'[Credit_Utilization_Ratio])
```
* **Evaluated Baseline Value:** `32.29%`

#### `High_Risk_by_Occupation`
Calculates high-risk profile count across occupational groupings.
```dax
High_Risk_by_Occupation = CALCULATE(COUNTROWS('paisabazaar data set'), 'paisabazaar data set'[Fraud_Flag] = 1)
```
