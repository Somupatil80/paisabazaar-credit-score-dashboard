# Paisabazaar Credit Score Dashboard

Interactive Tableau dashboard built from my Python EDA project.

## Objective
Identify which customer behaviours and financial factors signal credit risk.

## Dataset
Paisabazaar Credit Score Classification Dataset: 100,000 records, 12,500 customers, 8 months.

## Dashboard pages

### 1. Credit Score Overview
![Overview](dashboards/1_Credit_Score_Overview.png)

### 2. Customer Financial Analysis
![Financial Analysis](dashboards/2_Customer_Financial_Analysis.png)

### 3. Credit & Debt Analysis
![Credit and Debt](dashboards/3_Credit_and_Debt_Analysis.png)

### 4. Payment & Repayment Behaviour
![Payment Behaviour](dashboards/4_Payment_and_Repayment_Behaviour.png)


## Key insights
- Above 20% interest rate, 65% of records are Poor.
- Poor share rises from 7% (on time) to 61% (30+ days late).
- Customers paying only the minimum are 40% Poor vs 13% for those paying more.
- Occupation barely matters: every group is 26-31% Poor.

## Links
- Tableau Public: <https://public.tableau.com:9443/views/TransformingEDAstoDashboardsPaisabazaar_com/1_CreditScoreOverview2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link>
- <https://public.tableau.com:9443/views/TransformingEDAstoDashboardsPaisabazaar_com/2_CustomerFinancialAnalysis2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link>
- <https://public.tableau.com:9443/views/TransformingEDAstoDashboardsPaisabazaar_com/3_CreditandDebtAnalysis2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link>
- <https://public.tableau.com:9443/views/TransformingEDAstoDashboardsPaisabazaar_com/4_PaymentandRepaymentBehaviour2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link>
- Video walkthrough: <paste your link>
- EDA notebook: [Notebooks/Capstone_Project_2_EDA_Paisabazaar.ipynb](Notebooks/Capstone_Project_2_EDA_Paisabazaar.ipynb)
- Dataset: [data/dataset.csv](data/dataset.csv)
## Tools
Python (pandas, matplotlib, seaborn), Tableau Public
