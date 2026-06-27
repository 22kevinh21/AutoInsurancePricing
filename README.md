# Auto Insurance Price Optimization: Algorithmic Equity Analysis

**Role:** Data Analyst / Data Scientist  
**Tech Stack:** Python, Pandas, Scikit-Learn, Seaborn, Matplotlib, SQL (Relational Data Concepts)

## Project Overview
This project investigates the balance between actuarial risk-based pricing and profit-driven price optimization in personal auto insurance lines. By merging proprietary consumer premium data with localized 2015 American Community Survey (ACS) socio-economic metrics, this analysis tests whether pricing algorithms utilize non-risk proxy variables—such as neighborhood income or customer retention tenure—that may disproportionately impact specific demographic cohorts.

## The Data Pipeline
The analysis leverages a relational data architecture:
1. **Core Premiums Table:** Contains individual policyholder rates, pure actuarial risk estimates (`indicated_premium`), and final proposed rates (`selected_premium`).
2. **Geographic Definitions:** Maps internal territory codes to standardized US Zip Codes.
3. **Macroeconomic Census Data (ACS):** Merged via Zip Code to append localized median household incomes to individual policyholders.

## Key Insights & Exploratory Data Analysis
* **The Loyalty Tax:** Visualization of retention cohorts reveals that extreme premium markups (deviations from actuarial risk) are heavily concentrated on loyal customers (4-5 years of prior coverage), suggesting the exploitation of consumer price inelasticity.
* **Socio-Economic Penalty:** Regression analysis indicates a negative correlation between neighborhood median income and average premium markup percentages. Lower-to-middle income brackets ($50k-$75k) experience structurally higher percentage markups than wealthier demographics.

## Machine Learning & Overcoming Target Leakage
To quantify the drivers of the pricing algorithm, I built a `RandomForestRegressor`. 

**The Target Leakage Challenge:** An initial model predicting the final `selected_premium` achieved a suspicious R² score of 0.9997. Feature evaluation revealed that accounting variables (underlying premium, fixed expenses) were leaking the exact mathematical formula used to calculate the final price, masking the true algorithmic bias.

**The Solution & Results:**
I pivoted the target variable to predict the engineered **Markup Percentage** and removed the leaking variables. The corrected model (R²: ~0.49) successfully isolated the underlying behavioral pricing drivers. 
* **Finding:** While actuarial risk (`indicated_premium`) remains the primary driver, **Median Household Income** emerged as the second most heavily weighted feature in the algorithm, mathematically confirming the socio-economic bias identified during the EDA phase.

## Strategic Recommendations
1. **Algorithmic Fair-Lending Guardrails:** Establish strict bound limits within pricing optimization algorithms to restrict variance updates to a fixed percentage deviation from pure actuarial risk metrics.
2. **Proactive Compliance:** Deploy automated compliance protocols to ensure optimization adjustments do not disproportionately target lower-income communities or over-penalize long-term customer retention.

## How to Run This Project
1. Clone this repository.
2. The raw data files are not included due to size constraints. Download the foundational datasets from [Insert Kaggle Link Here] and place them in a local `data/` directory.
3. Run the `Insurance_Equity_Analysis.ipynb` notebook from top to bottom.
