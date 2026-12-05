# Junior Data Analyst Interview Preparation

## Part 1: Technical Interview Questions

### 1. What is a LEFT JOIN in SQL?

A LEFT JOIN combines records from two tables based on a related column. It returns all records from the left table and matching records from the right table. If there is no match, the right-table columns contain NULL.

**Example:** I can use a LEFT JOIN to combine a customers table with a transactions table while keeping all customers, including those who have not made transactions.

### 2. How do you handle missing data in a dataset?

First, I identify missing values using tools such as Pandas. Then I investigate why the values are missing and decide how to handle them.

Possible approaches include:
- Removing rows when only a few records are affected and removal is appropriate.
- Filling numerical missing values with the mean or median when justified.
- Filling categorical missing values with the mode or an appropriate label.
- Keeping missing values when they carry useful information.

I avoid making assumptions before understanding the dataset.

### 3. What is the difference between mean and median?

The mean is calculated by adding all values and dividing by the number of observations. The median is the middle value after arranging the data in order.

The mean can be affected by extreme values, while the median is more resistant to outliers.

**Example:** If I am analysing customer spending and a few customers spend unusually large amounts, the median may represent typical spending better than the mean.

### 4. What is a p-value in hypothesis testing?

A p-value measures how surprising the observed results, or more extreme results, would be if the null hypothesis were true.

A small p-value, commonly below 0.05, provides evidence against the null hypothesis.

In my PesaPap capstone, I compared conversion rates between two experimental groups. The p-value was approximately 0.0052, which provided evidence of a difference between the groups.

### 5. How would you investigate a sudden drop in sales?

I would approach the problem systematically:

1. Confirm that the drop is real and not caused by missing or incorrect data.
2. Compare sales with previous days, weeks, or months.
3. Break down sales by product, location, customer segment, and acquisition channel.
4. Investigate possible causes, such as reduced traffic, product availability, pricing changes, or technical issues.
5. Present the findings and recommend actions supported by the data.

6. ## Part 2: Behavioural Interview Questions (STAR Method)

### 1. Tell me about a time you solved a challenging problem.

**Situation:** During my PLP Academy PesaPap Mobile Money Growth Analytics capstone, I worked with transaction data containing records that needed validation.

**Task:** My responsibility was to prepare reliable data for analysis and reporting.

**Action:** I used Python and Pandas to inspect the data, identify transactions occurring before customer signup dates, and remove those invalid records. I also checked for missing values and duplicate transaction IDs.

**Result:** I produced a cleaned dataset containing 8,263 valid transactions from the original 12,000 records. This provided a more reliable foundation for my analysis and dashboard.

### 2. Tell me about a time you learned something new to complete a task.

**Situation:** During my PLP Academy capstone, I needed to present my data analysis findings in a way that stakeholders could understand.

**Task:** I needed to develop a dashboard that communicated important business metrics and trends.

**Action:** I worked with Google Sheets and Looker Studio to connect my cleaned data, create KPI scorecards, build charts, and add filters for exploring the results.

**Result:** I created an interactive dashboard showing transaction volume, transaction value, product performance, county performance, acquisition channels, and A/B testing results. This strengthened my ability to communicate analytical findings visually.
