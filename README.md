# Thiranex Data Analytics Internship Project

## Exploratory Data Analysis (EDA) Project
**File:** `Task3_EDA_Data_Analytics.ipynb`

Analyzes a retail sales dataset (restaurant bill/tip transactions) to uncover patterns, trends, and key influencing factors, using statistical summaries and visualizations.

## Key Steps
- Data quality check: missing values and duplicates
- Statistical summaries of bill amount, tip amount, and tip percentage
- Univariate analysis: distributions of key numeric variables
- Trend analysis by day of week and meal time
- Correlation analysis and key influencing factors
- Segment analysis by party size, smoker status, and sex
- Structured report of insights and findings

## Key Findings
- Bill size is the strongest driver of tip amount, though tip *percentage* actually declines slightly as bills grow
- Weekends and dinner service show the highest average transaction value
- Party size affects tipping behavior non-linearly
- Smoker status and sex show only weak effects on tip percentage

## Tech Stack
Python, pandas, numpy, matplotlib, seaborn

## Folder Structure
├── Task3_EDA_Data_Analytics.ipynb
├── retail_sales_raw.csv
└── plots/          # saved chart images
