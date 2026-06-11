# Walmart Black Friday Customer Spending Analysis

## Project Overview

This project analyzes Walmart Black Friday sales data to understand customer purchasing behavior and determine whether spending patterns differ significantly across demographic groups.

The analysis combines Exploratory Data Analysis (EDA) with statistical techniques such as the Central Limit Theorem (CLT) and Confidence Intervals to support data-driven business decisions.

---

## Business Problem

Walmart wants to understand:

- Do women spend more than men?
- Which customer segments generate the highest revenue?
- How does age impact spending behavior?
- Does marital status influence purchase amounts?
- How can Walmart improve marketing and customer targeting?

---

## Dataset Information

Dataset Size:

- 150,255 transactions
- 10 features
- No missing values

Key Features:

- User ID
- Product ID
- Gender
- Age
- Occupation
- City Category
- Stay in Current City Years
- Marital Status
- Product Category
- Purchase Amount

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- SciPy
- Jupyter Notebook

---

## Statistical Concepts Used

### Central Limit Theorem (CLT)

Used to understand sampling distributions and estimate population parameters.

### Confidence Intervals

Calculated 95% confidence intervals for customer spending across gender groups.

### Sampling Analysis

Studied the impact of increasing sample sizes on confidence interval width and estimate reliability.

---

## Project Workflow

### 1. Data Understanding

- Dataset Structure
- Data Types
- Descriptive Statistics

### 2. Data Quality Check

- Missing Value Analysis
- Dataset Validation

### 3. Exploratory Data Analysis

#### Univariate Analysis

- Purchase Distribution
- Gender Distribution

#### Bivariate Analysis

- Purchase vs Gender
- Purchase vs Marital Status
- Purchase vs Age Group

### 4. Statistical Analysis

- Mean Spending Comparison
- Confidence Interval Estimation
- CLT Demonstration
- Sample Size Impact Analysis

---

## Key Findings

### Gender Analysis

Customer Distribution:

- Male Customers: 113,676
- Female Customers: 36,579

Average Purchase:

- Male: ₹9,476
- Female: ₹8,786

Although males spend slightly more on average, statistical analysis shows that the difference is not strong enough for aggressive gender-based targeting.

---

### Confidence Interval Analysis

95% Confidence Intervals:

Male Spending:

9447 – 9506

Female Spending:

8738 – 8834

Confidence intervals provide a more reliable estimate than comparing means alone.

---

### Sample Size Impact

As sample size increases:

- Confidence intervals become narrower
- Estimates become more reliable
- Sampling error decreases

This demonstrates the Central Limit Theorem in practice.

---

### Marital Status Analysis

Average Spending:

- Unmarried: ₹9,297
- Married: ₹9,325

Insight:

Married customers spend slightly more than unmarried customers.

---

### Age Group Analysis

Highest Spending Segment:

- Age 51–55

Strong Revenue-Contributing Segments:

- Age 26–35
- Age 36–45
- Age 51–55

Lowest Spending Segment:

- Age 0–17

---

## Business Insights

### Customer Behavior

- Male customers appear to spend slightly more.
- Spending distributions between genders largely overlap.
- Married customers show higher purchasing behavior.
- Middle-aged customers contribute the majority of revenue.

### Statistical Insight

The observed gender spending difference is relatively small compared to overall purchase variability.

Therefore, demographic targeting solely based on gender may not provide significant business value.

---

## Recommendations

### 1. Avoid Gender-Based Marketing

Focus on customer behavior rather than gender segmentation.

### 2. Target High-Value Segments

Prioritize:

- Age 26–45
- Age 51–55
- Married Customers

### 3. Personalized Promotions

Use historical purchasing behavior for recommendation systems and personalized offers.

### 4. Family-Oriented Bundles

Create package deals targeting married and family-oriented customers.

### 5. Loyalty Programs

Reward repeat and high-spending customers with loyalty incentives.

---

## Visualizations Included

- Purchase Distribution Histogram
- Gender Distribution Analysis
- Purchase vs Gender Boxplot
- Purchase vs Marital Status Boxplot
- Purchase vs Age Group Boxplot
- Confidence Interval Analysis

---

## Project Structure

walmart-black-friday-analysis/

│

├── Walmart_BlackFriday_Analysis.ipynb

├── walmart_data.csv

├── README.md

├── images/

│   ├── purchase_distribution.png

│   ├── gender_analysis.png

│   ├── confidence_intervals.png

│   ├── marital_status_analysis.png

│   └── age_analysis.png

│

└── project_report.pdf

---

## Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Central Limit Theorem
- Confidence Intervals
- Hypothesis Thinking
- Data Visualization
- Business Recommendation Framework
- Python Programming

---

## Project Outcome

This project demonstrates how statistical techniques can be applied to real-world retail data to make informed business decisions. The analysis shows that behavioral and demographic factors such as age and marital status provide stronger marketing opportunities than simple gender-based segmentation.

---

## Author

Rishabh Kumar Singh

Aspiring Data Analyst

Skills:
SQL | Python | Statistics | Pandas | NumPy | Tableau | Excel
