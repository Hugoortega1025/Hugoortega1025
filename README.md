# Hugo Ortega-Morales | [LinkedIn](https://www.linkedin.com/in/hugo-ortega-morales/) | [Portfolio](https://hugo-ortega-portfolio.plumalder1028.chatgpt.site/)
### Data Science & Analytics | Python · SQL · Statistics · Machine Learning · Tableau

---

I build end-to-end data science projects that turn messy data into forecasts, tested findings and clear recommendations: from framing the business question and cleaning the data, through SQL pipelines, statistical modeling and validation, to a dashboard a manager can read in seconds.

I am completing an MS in Data Science at Pace University, with an undergraduate foundation in Applied Mathematics and Statistics. My focus is statistical rigor that leads to decisions: checking model assumptions, validating on data the model has never seen, and being clear about what the evidence does and does not show.

---

## Featured Projects

| # | Project | Domain | Core Methods |
|---|---------|--------|-------------|
| 1 | [Gym Membership Churn: Who to Call Each Month](https://github.com/Hugoortega1025/gym-membership-churn) | Fitness / Subscriptions | SQL Pipeline (DuckDB) · Logistic Regression · Gradient Boosting · Time-Based Validation · Bootstrap |
| 2 | [Health Insurance Claim Cost Forecasting](https://github.com/Hugoortega1025/health-insurance-claims-analysis) | Healthcare / Insurance | Regression · Gradient Boosting · Cross-Validation · SQL · Tableau |
| 3 | [Retail A/B Testing & Segmentation](https://github.com/Hugoortega1025/retail-ab-testing-segmentation) | Retail | Quasi-Experimental Design · Statistical Inference · Python |
| 4 | [Bank Marketing Conversion Drivers](https://github.com/Hugoortega1025/bank-marketing-conversion-driver-analysis) | Banking / Marketing | SQL · Star Schema · Leakage Prevention · Tableau |

---

### 1. Gym Membership Churn: Who to Call Each Month
Python · SQL (DuckDB) · scikit-learn

[→ Repository](https://github.com/Hugoortega1025/gym-membership-churn) | [→ Methods and results](https://github.com/Hugoortega1025/gym-membership-churn/blob/main/cs676/README.md)

End-to-end churn project for a six-location gym chain, on a synthetic membership system export I designed to mirror a real one (3 years, 23,327 members, 2.9 million check-ins). Validated 12 source tables, built a tested SQL pipeline into a member-by-month analysis table (351,671 rows) with only what the gym knew at each point in time, and trained models to rank which members each front desk should call each month. Models were validated by time and judged at the front desk's real capacity against the gym's existing rule.

Key finding: with the same 8,622 calls, a logistic regression ranking reached 47% more members who went on to cancel than the gym's "no visit in 21 days" rule (414 vs 282; bootstrap 95% interval: 95 to 170 more). The rule mostly calls long-time members who already stopped coming; the members most likely to cancel next are first-year members who still visit a little, which points to onboarding rather than "we miss you" outreach.

---

### 2. Health Insurance Claim Cost Forecasting
Python · SQL (DuckDB) · statsmodels · scikit-learn · Tableau

[→ Repository](https://github.com/Hugoortega1025/health-insurance-claims-analysis) | [→ Tableau Dashboard](https://public.tableau.com/views/Insurance_Dashboard_17916830318640/ClaimCostForecasting)

Forecast health insurance claim costs for 1,332 members to help an insurer budget for future claims and target prevention programs. Regression diagnostics revealed that obesity raises costs mainly for smokers; modeling this interaction removed systematic forecast errors of about $7,000 in the highest-cost segment. The final gradient boosting model, chosen by cross-validation and tested once on held-out members, is off by about $3,700 per member on average, 55% less error than a flat estimate, and an explainable linear model comes within 4–9% of it.

Key finding: smokers with obesity are 11% of members but 34% of claim costs. Recommended a prevention pilot with a comparison group to measure real savings, and showed gender can be removed from the model with no loss of accuracy.

---

### 3. Retail A/B Testing & Customer Segmentation
Python · scipy · Quasi-Experimental Design

[→ Repository](https://github.com/Hugoortega1025/retail-ab-testing-segmentation) | [→ Deliverable](https://github.com/Hugoortega1025/retail-ab-testing-segmentation/blob/main/Quantium_Retail_Analytics_Deliverable.pdf)

Evaluated a new store layout trial across 264,836 transactions and 270 stores using a matched-control design, the standard approach when random assignment isn't possible, and identified the customer segments driving chip category revenue.

Key finding: Store 77 showed a statistically significant, sustained sales uplift, confirmed by both a sales test and a customer-traffic test. The effect was driven by more customers rather than higher spend per customer, which matched the revenue profile of one of the two most valuable customer segments.

---

### 4. Bank Marketing Conversion Drivers
SQL · Databricks · Star Schema · Tableau

[→ Repository](https://github.com/Hugoortega1025/bank-marketing-conversion-driver-analysis) | [→ Tableau Dashboard](https://public.tableau.com/views/Bank_Telemarketing_17853686325390/Dashboard1)

Modeled 41,176 telemarketing contacts into a star schema and used SQL to find which customers, contact histories and economic conditions predict term-deposit conversion, while excluding call duration from all targeting logic because it is only known after the call (target leakage).

Key finding: customers in high-converting life stages with prior contact history convert at 44.3%, nearly 4× the 11.3% baseline. Capping outreach at 3 attempts per lead would cut 18.5% of call volume while forgoing only 12% of conversions.

---

## Technical Stack

- Languages: Python · SQL
- Python: pandas · NumPy · statsmodels · scikit-learn · SciPy · matplotlib · seaborn
- Data and BI: DuckDB · Databricks · MySQL · Tableau · Excel
- Methods: Multiple Regression & Diagnostics · GLMs · Cross-Validation · Gradient Boosting · Random Forest · Regularization · A/B Testing & Quasi-Experimental Design · Confidence Intervals · Bootstrap · Time-Based Validation · Segmentation · Relational & Star Schema Design

---

## Background

- MS in Data Science, Pace University (expected December 2027)
- BA in Applied Mathematics (Statistics Track), Siena University
- Bilingual: English & Spanish
- Passionate about football, which is where my interest in analytics started; the methods travel to any domain


