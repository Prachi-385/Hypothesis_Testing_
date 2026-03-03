# Objective

To analyze how payment method (Cash vs Card) influences fare amount and passenger distribution, and to identify statistically significant differences in spending behavior.

🔹 Tools & Technologies
- Python
- Pandas
- Matplotlib
- SciPy (Hypothesis Testing)
- Statsmodels

🔹 Key Steps Performed
1️⃣ Data Cleaning
- Handled missing values
- Converted data types
- Filtered invalid fare entries

2️⃣ Exploratory Data Analysis (EDA)
- Compared fare distribution by payment type
- Analyzed passenger count distribution
- Created pivot tables for percentage breakdown

3️⃣ Visualization
- Stacked horizontal bar charts
- Percentage distribution plots
- Histogram comparison (Cash vs Card)
- Clean red gradient color theme for dashboard consistency

4️⃣ Statistical Testing
- Performed Welch’s Independent T-Test to test:
- H0 (Null Hypothesis):
There is no significant difference in average fare between Cash and Card payments.
- H1 (Alternative Hypothesis):
There is a significant difference in average fare between Cash and Card payments.

Used:

scipy.stats.ttest_ind(equal_var=False)

This helped determine whether observed differences were statistically significant.

📈 Key Insights (Example – You Can Modify Based on Your Output)
- Card payments showed higher average fare compared to cash.
- The difference was statistically significant (p < 0.05).
- Majority of single-passenger trips preferred card payments.
- Digital payments dominate higher-value rides.
