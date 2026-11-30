# Power Query M ETL Documentation

This document describes the data ingestion and transformation pipeline implemented in Power Query M for the **Paisabazaar Credit Risk and Banking Fraud Analytics** report.

The M code was extracted directly from the report partition metadata (`TMSCHEMA_PARTITIONS`) inside `Powerbi Project paisabazaar.pbix`.

---

## 1. Complete Power Query M Script

```powerquery
let
    // 1. Ingest raw CSV data
    Source = Csv.Document(
        File.Contents("C:\Users\ujwal\Downloads\paisabazaar data set.csv"),
        [Delimiter=",", Columns=28, Encoding=1252, QuoteStyle=QuoteStyle.None]
    ),

    // 2. Promote first row to column headers
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),

    // 3. Cast fields to strict numeric and text types
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{
        {"ID", Int64.Type}, 
        {"Customer_ID", Int64.Type}, 
        {"Month", Int64.Type}, 
        {"Name", type text}, 
        {"Age", Int64.Type}, 
        {"SSN", Int64.Type}, 
        {"Occupation", type text}, 
        {"Annual_Income", type number}, 
        {"Monthly_Inhand_Salary", type number}, 
        {"Num_Bank_Accounts", Int64.Type}, 
        {"Num_Credit_Card", Int64.Type}, 
        {"Interest_Rate", Int64.Type}, 
        {"Num_of_Loan", Int64.Type}, 
        {"Type_of_Loan", type text}, 
        {"Delay_from_due_date", Int64.Type}, 
        {"Num_of_Delayed_Payment", Int64.Type}, 
        {"Changed_Credit_Limit", type number}, 
        {"Num_Credit_Inquiries", Int64.Type}, 
        {"Credit_Mix", type text}, 
        {"Outstanding_Debt", type number}, 
        {"Credit_Utilization_Ratio", type number}, 
        {"Credit_History_Age", Int64.Type}, 
        {"Payment_of_Min_Amount", type text}, 
        {"Total_EMI_per_month", type number}, 
        {"Amount_invested_monthly", type number}, 
        {"Payment_Behaviour", type text}, 
        {"Monthly_Balance", type number}, 
        {"Credit_Score", type text}
    }),

    // 4. Feature Engineering: Income Group Segmentation
    #"Added Conditional Column" = Table.AddColumn(#"Changed Type", "Income_group", each 
        if [Annual_Income] <= 25000 then "Low(<25K)" 
        else if [Annual_Income] <= 50000 then "lower_Middle(25K-50K)" 
        else if [Annual_Income] <= 100000 then "Middle(50K-100K)" 
        else if [Annual_Income] <= 200000 then "Upper_Middle(100K-200K)" 
        else "High(>200K)"
    ),

    // 5. Feature Engineering: Demographic Age Group Binning
    #"Added Conditional Column1" = Table.AddColumn(#"Added Conditional Column", "Age_Group", each 
        if [Age] <= 25 then "18-25" 
        else if [Age] <= 35 then "26-35" 
        else if [Age] <= 50 then "36-50" 
        else "50-100"
    ),

    // 6. Feature Engineering: Credit Utilization Tiering
    #"Added Conditional Column2" = Table.AddColumn(#"Added Conditional Column1", "Utilization_Class", each 
        if [Credit_Utilization_Ratio] <= 30 then "Low(<30)" 
        else if [Credit_Utilization_Ratio] <= 70 then "Medium(31-70%)" 
        else "High(>70%)"
    ),

    // 7. Feature Engineering: Ordinal Credit Score Mapping
    #"Added Conditional Column3" = Table.AddColumn(#"Added Conditional Column2", "Custom", each 
        if [Credit_Score] = "Poor" then 1 
        else if [Credit_Score] = "Standard" then 2 
        else if [Credit_Score] = "Good" then 3 
        else 4
    )
in
    #"Added Conditional Column3"
```

---

## 2. Pipeline Breakdown

### Step 1: Extraction & Delimiter Parsing
* Ingests CSV using Windows-1252 character encoding with comma separation across 28 columns.

### Step 2: Header Promotion
* Promotes first record to schema header.

### Step 3: Type Enforcement
* Coerces numerical strings to `Int64.Type` (integer metrics, counts, IDs) and `type number` (monetary balances, salaries, interest rates, ratios) to prevent implicit calculation errors downstream in DAX.

### Step 4 to 7: Pre-Aggregate Binning (Feature Engineering)
* **`Income_group`:** Stratifies income into 5 discrete tiers to enable filtering across socioeconomic bands.
* **`Age_Group`:** Groups applicant age into life-stage brackets (`18-25`, `26-35`, `36-50`, `50-100`).
* **`Utilization_Class`:** Applies credit risk standards:
  * `< 30%`: Recommended utilization tier
  * `31% - 70%`: Moderate risk
  * `> 70%`: Critical credit stress tier
* **`Custom`:** Assigns an integer sequence (1 to 4) to `Credit_Score` values to enable deterministic sorting in visual axes.

---

## 3. Repointing Data Source in Power BI Desktop

To refresh or modify the underlying data source path on a different computer:
1. Open `Powerbi Project paisabazaar.pbix` in **Power BI Desktop**.
2. Click **Transform data** $\rightarrow$ **Data source settings**.
3. Select the `paisabazaar data set.csv` entry and click **Change Source...**.
4. Browse to your local copy of the CSV file (or the sample located in `data_sample/sample_data.csv`) and select **Close & Apply**.
