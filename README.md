# 🏦 Bank Loan Performance Analysis (Python)

A comprehensive data science solution that analyzes 38,000+ loan applications to identify repayment trends and risk patterns, reducing manual reporting time by ~70% through automated insights.

## 📌 Table of Contents
* [Overview](#overview)
* [Business Problem](#business-problem)
* [Dataset](#dataset)
* [Tools and Technologies](#tools-and-technologies)
* [Method](#method)
* [Key Insights](#key-insights)
* [Output / Visualizations](#output--visualizations)
* [Result](#result)
* [Author & Contact](#author--contact)

## Overview
This project features a deep-dive analysis of bank lending activities. By transforming raw financial data into interactive Python-based visualizations, the project provides a 360° view of loan health, borrower demographics, and regional performance to support data-driven strategic decision-making.

> 📖 **Note:** A static PDF version of the full analysis is available [here](./Bank_Loan_Performance_Analysis.pdf) for quick viewing of the notebook outputs.

## Business Problem
Financial institutions face challenges in monitoring real-time loan portfolio health. Key business challenges addressed in this project include:
* **Risk Categorization:** Difficulty in distinguishing between **Good vs. Bad Loans** and understanding their specific financial impact.
* **Trend Visibility:** Lack of visibility into **MTD (Month-To-Date)** trends for applications and funded amounts, making it hard to track monthly growth.
* **Risk Correlation:** Inability to quickly correlate **Debt-to-Income (DTI)** ratios and interest rates with default risks.
* **Operational Inefficiency:** Manual reporting processes that were slow, prone to human error, and delayed decision-making.

## Dataset
* **Source File:** `financial_loan.xlsx`
* **Size:** 38,576 rows | 24 columns
* **Key Metrics Analyzed:**
    * **Total Loan Applications:** 38.6K
    * **Total Funded Amount:** $435.8M
    * **Total Amount Received:** $473.1M
    * **Average Interest Rate:** 12.05%
    * **Average Debt-to-Income (DTI):** 13.33%

## Tools and Technologies
* **Python** – Core analysis
* **Pandas & NumPy** – Data manipulation and numerical operations
* **Matplotlib & Seaborn** – Static statistical visualizations
* **Plotly** – Interactive web-based visualizations
* **Excel** – Initial data source

## Method
1. **Data Cleaning & Preparation:** 
    * Handled missing values and standardized date formats.
    * Categorized loans into **"Good"** (Fully Paid/Current) and **"Bad"** (Charged Off).
2. **Exploratory Data Analysis (EDA):**
    * Calculated critical KPIs (MTD, YoY growth indicators).
    * Segmented data by state, employment length, and loan purpose.
3. **Automated Analysis Pipeline:**
    * Developed a modular workflow in Jupyter Notebook to process raw data and output performance metrics instantly.
4. **Interactive Visualization:**
    * Built Treemaps for home ownership analysis and Line/Area charts for seasonality trends.

## Key Insights
* **Loan Health:** **86.18%** of loans are classified as "Good," while **13.82%** are "Bad" (Charged Off).
* **Funding Trends:** December 2021 saw a significant peak with a funded amount of **$53.98M**.
* **Risk Factors:** Identified high-risk borrower groups by correlating employment length and loan purpose (e.g., debt consolidation vs. home improvement).
* **Regional Activity:** State-wise lending distribution revealed high-growth regional clusters and areas requiring stricter credit checks.

## Output / Visualizations
The analysis includes several key visual components combining data summaries and graphical representations:

### 1. Monthly Trends
* **Analysis:** Tracking funding patterns over time to identify seasonality. December shows the highest engagement.
* **Visual:** 

  ![Monthly Funding Trends](images/Total_funded_amount_month.png)

### 2. Home Ownership Analysis
* **Analysis:** Visualizing application volume and risk distribution by housing status (Rent, Mortgage, Own).

* **Visual:** 

  ![Home Ownership Distribution](images/home_ownership_total_application.png)

### 3. Loan Term Analysis
* **Analysis:** Comparing the performance and popularity of **36-month vs. 60-month** loan terms.
* **Visual:** 

  ![Loan Term Distribution](images/total_loan_application_recived.png)

### 4. Good vs. Bad Loan Comparison
* **Analysis:** A side-by-side financial breakdown of healthy loans versus defaulted loans to assess portfolio impact.
* **Visual:** 

  ![Good vs Bad Loan Comparison](images/good_loan-vs-bad_loan_distribution.png)

## Result
This project transformed raw lending data into **actionable financial intelligence**.
* **Efficiency:** Reduced manual reporting time by approximately **70%**.
* **Strategic Value:** Provided stakeholders with a clear framework to monitor loan defaults and borrower health.
* **Accuracy:** Enabled precise tracking of progress against annual funding goals through automated KPI calculation.

## Author & Contact
**Chirag Sharma**
* [GitHub](https://github.com/chirag8077-hub)
* [LinkedIn](https://www.linkedin.com/in/chirag-sharma-10607a247)
* [Email](mailto:chiri8077@gmail.com)