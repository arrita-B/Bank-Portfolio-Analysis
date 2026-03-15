# Banking Portfolio Analysis Dashboard — Power BI

## Introduction

This dashboard was built as part of an analytics project for a commercial banking institution operating across multiple regions and serving **Retail, SME, and Corporate** clients. The analysis covers the period **2021–2024** and is designed for **leadership**, providing a data-driven performance assessment of the bank's lending portfolio, its profitability and risks and a brief analysis of its customers and branch performance. 

The report is built to answer four core strategic questions:

1. How has the loan portfolio evolved over time?
2. What drives profitability and interest income?
3. Where are risk concentrations and delinquency exposures?
4. How do customer segments and branches perform?

---

## Dashboard Structure

The report consists of **7 pages** in total:

| Page | Type | Purpose |
|------|------|---------|
| Homepage | Navigation | Entry point with report overview and page links |
| 1 — Portfolio Evolution | Main | Loan portfolio growth, trends, and product mix |
| 2 — Profitability | Main | Interest income, fee income, yields, and margin trends |
| 3 — Risk | Main | Default rates, delinquency pipeline, Expected Credit Loss, and risk concentration |
| 4 — Branch & Customer Performance | Main | Segment revenue, branch efficiency, and digital adoption |
| More on Year 2022 - Deep Dive | Analytical | Extended breakdown for more thorough analysis |
| Tooltip Page | Supporting | Context tooltips used within the Risks page |

---

## Skills Showcased

- **Data Transformation (ETL) with Power Query**
  Loaded the data from CSV files, cleaned, shaped, and prepared raw data including handling of nulls, data type corrections, column creation, and normalisation across loan and transaction tables.

- **Data Modeling**
  Established clear relationships between fact and dimension tables to support accurate cross-filtering and time-intelligence calculations.

- **DAX Measures**
  Formulated measures for key financial KPIs including Median Yearly Salary, Portfolio Yield, Profitability Margin,Default Rate etc.

- **Time-Based & Variance Analysis**
  Year-over-year comparisons and trend tracking across the 2021–2024 period to identify growth patterns and anomalies.

- **Advanced Visuals**
  Utilises Column, Bar, Line, Area, Scatter, Ribbon, Waterfall, and Funnel charts to communicate insights.

- **Interactive Reporting**
  - **Slicers** for dynamic filtering by segment, product, and year
  - **Buttons and Bookmarks** for page navigation
  - **Tooltip Page** for contextual on-hover detail
  - **Homepage** as a structured entry point for leadership users

---

## Data Peeparation and Cleaning

The raw dataset required the following preparation steps before analysis:

- **Data consolidation:** Combined multiple source files into a single unified fact table using append queries in Power Query.
- **Null handling:** Identified and resolved missing values across the fact and dimension tables.
- **Data type correction:** Standardised date formats, ensured numeric fields were correctly typed for calculations.
- **Deduplication:** Verified loan-level uniqueness to prevent overcounting in volume KPIs.
- **Normalisation:** Aligned segment labels and branch names across tables to ensure consistent filtering across the model.
- **Column creation:** Derived new columns including loan age buckets, delinquency day bands, and risk tier classifications.
---

## Dashboard Overview

### Homepage
The entry point to the report. Provides a brief summary of the dashboard's purpose and navigation buttons to all four main analysis pages. Designed for quick orientation for executive users.

---

### Page 1: Portfolio Evolution

![Dashboard Page 1](/images/Page%201-Loan%20Portfolio.png)

This page answers: *How has the loan portfolio evolved over time?*

The active portfolio has reached **€1.4 billion**, reflecting a **47.89% growth** with **4,523 active loans**. Total loan amounts issued have trended upward overall, though 2022 shows a light dip explained by a contraction in average loan size, driven primarily by Credit Line and SME Term Loan products, likely a response to economic uncertainty. Despite lower average amounts, loan count grew, indicating the bank was lending more broadly in smaller sizes.

From 2023 onward, both loan count and loan amounts recovered sharply, reaching record highs by 2024. The active portfolio is predominantly structured around medium-term products, with the highest share in Auto Loans, followed by SME and Retail products.

---

### Page 2: Profitability

![Dashboard Page 2](/images/Page%202%20-%20Profitability.png)

This page answers: *What factors drive profitability and interest income?*

Key KPIs:
- **Interest income: €279.66M** — up **82.98%** since 2021
- **Fee income (origination fees): €76.53M**
- **Average interest rate: 6.4%**
- **Portfolio yield: 8.5%** (declining trend, down 4.77% from baseline)
- **Profit margin: 79.97%** (also declining year-over-year)

There seems to be a paradox because the bank is growing its portfolio while becoming progressively less profitable. Interest and fee rates across all products have remained stable, ruling out pricing erosion as the cause. The data suggests that the compression in profitability is primarily associated with rising expected credit losses, indicating weakening credit quality. This points to deteriorating credit quality as the core profitability risk.

Interest income is dominated by **Retail and SME segments**, with **Auto Loans** generating the highest interest income of any product.

---

### Page 3: Risk

![Dashboard Page 3](/images/Page%203%20-%20Risks.png)

This page answers: *Where are risk concentrations and delinquency exposures?*

Key KPIs:
- **84 total defaulted loans**, with the count declining over time
- **Default rate: 0.49%**
- **Average days past due: 56 days**

While the portfolio appears healthy at surface level, deeper analysis reveals a concentration problem centred on the **SME segment**:

- SME loans occupy the **worst quadrant** of the risk-profitability scatter plot — medium-sized loans with the highest expected credit losses.
- Corporate loans are the most efficient with the largest loan sizes with the lowest loss rates.
- Retail loans carry a high loss rate relative to size but manageable absolute exposure.
- The delinquency pipeline shows an abnormal distribution, with fewer accounts in the early **1–30 day** bucket than expected, suggesting that delinquencies are not being flagged early enough. This points to a collections process or contract-level monitoring gap.
- SME is the most represented segment at every stage of the delinquency funnel.

**Conclusion:** SME credit quality is a systemic problem that is not being resolved at any stage of the collections process. Leadership should review both SME underwriting standards and the collections workflow.

---

### Page 4: Branch & Customer Performance

![Dashboard Page 4](/images/Page%204%20-%20cons%20and%20branches.png)

This page answers: *How do customer segments and branches perform?*

Key KPIs:
- **Revenue per customer is growing** although transaction count per customer remains low. This indicates that customers primarily engage for loans and do not use the bank's broader services.
- **Revenue per employee is increasing** reflecting operational efficiency. Although a more detailed analysis should be done to confirm this.
- **Digital adoption rate: 61%** indicating shifts toward digital channels.

**Segment insights:**
- Retail customers show the highest engagement (deposits, loan repayments, transfers) though the high transfer volume warrants monitoring.
- SME customers show elevated cash withdrawals, consistent with cash flow stress and explaining their higher delinquency rates.
- SME is simultaneously the bank's **fastest-growing revenue segment** and its **most financially stressed**.

**Branch insights:**
- **Peja** leads on revenue per employee.
- **Gjilan** generates the highest total revenue.
- **Prizren** is the least efficient despite high activity volume.
- Branch efficiency varies significantly by city, indicating targeted interventions are needed rather than a portfolio-wide approach.

---

## Key Findings & Recommendations

| Area | Finding | Recommendation |
|------|---------|----------------|
| SME Credit Quality | SME drives the highest ECL and dominates the delinquency pipeline at every stage | Review SME underwriting standards; apply stricter eligibility criteria |
| Collections Process | Delinquency pipeline skewed toward later buckets (31–60 days+) | Strengthen early warning systems and collections outreach at the 1–30 day stage |
| Profitability Trend | Margin declining despite revenue growth | Monitor ECL trajectory closely; link portfolio growth targets to credit quality thresholds |
| Branch Efficiency | Significant variance across cities | Deploy targeted performance reviews in Prizren; replicate Peja/Gjilan practices |
| Customer Engagement | Low transaction count per customer | Develop cross-sell strategies to increase product depth per client |
| Digital Adoption | 61% digital adoption | Continue digital channel investment; set targets for improvement by segment |

---

## Conclusion

This project was built primarily to demonstrate data analysis skills and the practical application of Power BI in a real-world financial context, from raw data preparation through to executive-level storytelling. It showcases the ability to move beyond surface-level dashboards and extract meaningful business insights from complex, multi-dimensional data.

The analysis goes deeper to identify a **systemic SME credit quality risk** that is suppressing profitability despite strong portfolio growth. Leadership can use these insights to prioritise underwriting reforms, recalibrate risk models, and target branch-level interventions with confidence.


---

*Analysis period: 2021–2024 | Tool: Microsoft Power BI | Audience: Leadership*
