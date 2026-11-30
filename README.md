# Paisabazaar Banking Fraud & Credit Risk Analytics

A production-grade retail banking business intelligence and credit risk analytics dashboard developed in **Microsoft Power BI Desktop**. This project analyzes consumer credit applications, debt-to-income stress, repayment delinquency, and multi-factor high-risk fraud flags across 100,000 credit applications and 12,500 distinct retail borrowers.

---

## Interactive Slicer Demo

![Paisabazaar Interactive Dashboard Demo](screenshots/paisabazaar_demo.gif)

*Figure 1: Interactive filtering across Credit Score categories and Age Groups, demonstrating live KPI and visual recalculation.*

> [!NOTE]
> A full-resolution MP4 recording of this walkthrough is available at [`screenshots/paisabazaar_demo.mp4`](screenshots/paisabazaar_demo.mp4).

---

## Dashboard Overview

![Paisabazaar Banking Fraud Risk Dashboard](screenshots/02_dashboard_canvas_view.png)

*Figure 2: Paisabazaar Banking Fraud Risk Dashboard report canvas view.*

![Power BI Desktop Application View](screenshots/01_dashboard_full_view.png)

*Figure 3: Complete Power BI Desktop application workspace view.*

---

## Business Context & Problem Statement

In retail financial services and credit marketplaces like Paisabazaar, evaluating credit risk and identifying early indicators of fraudulent applications or credit distress is essential for protecting loan books, optimizing risk-adjusted margins, and maintaining capital adequacy.

This report evaluates applicant behavior across four primary risk dimensions:
1. **Credit Utilization Pressure:** Identifying borrowers who draw greater than 80% of their available credit card limits.
2. **Repayment Delinquency:** Tracking past due days and frequency of delayed payments ($\ge 3$ missed billing cycles).
3. **Over-Leveraging:** Tracking multiple simultaneous loan facilities ($\ge 4$ concurrent loans).
4. **Credit Rating Decay:** Analyzing debt service burden across subprime ("Poor"), "Standard", and "Good" credit categories.

By synthesizing these behavioral factors into a compound risk model, the dashboard provides credit risk underwriters and portfolio managers with actionable exposure metrics across occupations, age demographics, socioeconomic tiers, and time-series application cohorts.

---

## Executive Key Performance Indicators (KPIs)

The top summary card visual displays six core performance metrics computed across the complete 100,000 record application dataset:

| KPI Metric | Display Value | Exact Baseline | DAX Calculation / Definition |
| :--- | :--- | :--- | :--- |
| **Total Customers** | **13K** | 12,500 | `DISTINCTCOUNT('paisabazaar data set'[Customer_ID])` |
| **Total Applications** | **100K** | 100,000 | `COUNTROWS('paisabazaar data set')` |
| **Fraud Rate %** | **54.0%** | 54.049% | `DIVIDE([High_Risk_count], [Total_Application], 0)` |
| **Avg Annual Income** | **50.51K** | $50,505.12 | `AVERAGE('paisabazaar data set'[Annual_Income])` |
| **Avg Outstanding Debt**| **1.43K** | $1,426.22 | `AVERAGE('paisabazaar data set'[Outstanding_Debt])` |
| **High Risk Counts** | **54K** | 54,049 | `CALCULATE(COUNTROWS('paisabazaar data set'), 'paisabazaar data set'[Fraud_Flag] > 0.7)` |

---

## Visualizations & Analytical Breakdown

The dashboard canvas (`Page 1`, 1280 x 720 px) integrates three primary interactive slicers with six analytical charts:

### 1. Interactive Slicers (Left Control Panel)
* **Credit Score Category:** Filters the model by credit rating tier (`Poor`, `Standard`, `Good`).
* **Age Group:** Segments applicant demographics (`18-25`, `26-35`, `36-50`, `50-100`).
* **Income Group:** Segments applicants across five annual income brackets (`Low(<25K)`, `lower_Middle(25K-50K)`, `Middle(50K-100K)`, `Upper_Middle(100K-200K)`, `High(>200K)`).

### 2. Analytical Visualizations
* **Risk by Occupation (Horizontal Bar Chart):** Evaluates `High_Risk_count` across occupations. High-risk application volume is distributed evenly across standard occupational profiles (Lawyers: ~3.8K, Entrepreneurs: ~3.8K, Scientists: ~3.8K, Engineers: ~3.8K, Accountants: ~3.7K, Mechanics: ~3.7K), demonstrating that credit risk in this portfolio is driven by behavioral financial distress rather than occupational title alone.
* **Fraud Rate by Age Group (Clustered Column Chart):** Displays `Fraud Rate %` across age cohorts. Young borrowers (`18-25`) display the highest baseline risk rate (~55%), followed by the `26-35` cohort (~48%) and `36-50` cohort (~45%), whereas senior applicants (`50-100`) demonstrate significantly lower default rates (~20%).
* **EMI by Credit Score (Clustered Column Chart):** Evaluates `EMI_Burden` (ratio of monthly EMI payments to monthly net take-home pay) across credit tiers. Applicants with `Poor` credit scores exhibit the highest EMI burden index (`0.033`), compared to `Standard` (`0.024`) and `Good` (`0.023`).
* **Total Count by Credit Utilization Category (Donut Chart):** Visualizes borrower distribution across credit line utilization brackets (`Low(<30%)`, `Medium(31-70%)`, `High(>70%)`), with high-utilization borrowers representing 36.36% of the portfolio.
* **Delay from Due Date by Credit Score (Column Chart):** Summarizes cumulative days past due date across credit tiers. Applicants in the `Standard` category account for 1.05M total delayed days, followed by `Good` credit holders at 0.86M days.
* **Total High Risk by Month (Line Chart):** Tracks monthly high-risk application volume across observation months (January: 6,663; transitioning to ~6,834 applications in subsequent months).

---

## Data Architecture & Model Design

### 1. Composite Fraud Flag Logic
The classification model evaluates four primary distress criteria within a DAX calculated column:

```dax
Fraud_Flag = 
VAR utilhigh = IF('paisabazaar data set'[Credit_Utilization_Ratio] > 80, 1, 0)
VAR HighDelays = IF('paisabazaar data set'[Num_of_Delayed_Payment] >= 3, 1, 0)
VAR ManyLoans = IF('paisabazaar data set'[Num_of_Loan] >= 4, 1, 0)
VAR LowScore = IF('paisabazaar data set'[Credit_Score] = "Poor", 1, 0)
RETURN
IF(utilhigh + HighDelays + ManyLoans + LowScore >= 2, 1, 0)
```

Applicants satisfying two or more conditions are categorized as high-risk, establishing a multi-factor risk trigger.

### 2. Power Query M ETL Pipeline
Data transformation is handled upstream in Power Query M:
* Types are enforced across all 28 raw features (`Int64.Type` for identifiers and discrete counts, `type number` for continuous financial metrics).
* Derived conditional bins are generated:
  * `Income_group` (5 socioeconomic brackets)
  * `Age_Group` (4 generational cohorts)
  * `Utilization_Class` (3 utilization ranges: $<30\%$, $31\text{--}70\%$, $>70\%$)
  * `Custom` (Ordinal ranking integer: `Poor` = 1, `Standard` = 2, `Good` = 3, other = 4)

---

## Repository Structure

```
├── .gitignore                          # Excludes cache files, local auto-recovery, raw bulk CSVs
├── Powerbi Project paisabazaar.pbix   # Primary Power BI report file (preserved intact)
├── README.md                           # Project technical overview and dashboard documentation
├── screenshots/
│   ├── 01_dashboard_full_view.png      # Power BI Desktop interface and canvas layout
│   ├── 02_dashboard_canvas_view.png    # Report canvas view showing all charts and KPIs
│   ├── paisabazaar_demo.gif            # Lightweight animated walkthrough preview
│   └── paisabazaar_demo.mp4            # Full-resolution interactive demo video (16.0s, H.264)
├── docs/
│   ├── data_model_and_dax.md           # Full DAX measure catalogue and calculation logic
│   └── power_query_etl.md              # Complete Power Query M transformation code
└── data_sample/
    ├── sample_data.csv                 # Sanitized 50-row schema sample (no PII)
    └── data_dictionary.md              # Detailed attribute dictionary for all 32 fields
```

---

## Getting Started

### Prerequisites
* Windows 10 or Windows 11
* [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (July 2024 or later recommended)

### Opening the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/Ujwal-Bamb/PowerBi-project.git
   cd PowerBi-project
   ```
2. Double-click `Powerbi Project paisabazaar.pbix` to launch the report in Power BI Desktop.
3. The report will load with all 19 visual containers, DAX measures, and visual formatting pre-rendered.

### Repointing to the Local Sample Data
If you wish to refresh or modify the data source:
1. In Power BI Desktop, navigate to **Home** $\rightarrow$ **Transform data** $\rightarrow$ **Data source settings**.
2. Select the data source and click **Change Source...**.
3. Point the file path to `data_sample/sample_data.csv` (or your full local CSV dataset) and click **Close & Apply**.

---

## Dataset Scope & Limitations

* **Dataset Profile:** The underlying data represents an anonymized, structured retail banking portfolio of 100,000 application snapshots across 12,500 unique customer entities observed over an 8-month period.
* **Anonymization & Privacy:** All individual identifiers (such as applicant names and SSN records) have been anonymized or masked in public data samples.
* **Scope:** The model focuses on consumer credit lines (credit cards, personal loans, auto loans, and mortgages). It is intended for credit risk analysis, default prevention research, and reporting demonstrations.
