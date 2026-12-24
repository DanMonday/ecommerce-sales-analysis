# E-commerce Sales Analysis

## Project Overview

This project focuses on analyzing e-commerce sales data using SQL, Python, and Tableau. The goal is to explore sales performance, identify business trends, investigate customer behavior, and apply statistical methods to discover relationships and differences between business metrics.

The analysis was performed using data retrieved from Google BigQuery, processed and analyzed in Python, and presented through an interactive Tableau dashboard.

## Business Objectives

- Analyze sales performance across regions and countries.
- Identify top-performing product categories.
- Explore sales distribution across devices and traffic channels.
- Investigate registered users and newsletter subscription behavior.
- Analyze sales trends over time.
- Identify relationships between sessions, sales, and other business metrics.
- Apply statistical tests to compare groups and validate findings.

## Dataset Description

The dataset was extracted from Google BigQuery by combining multiple tables related to sessions, session parameters, accounts, orders, and products.

**Dataset overview:**
- Total records: 349,545
- Total columns: 18
- Analysis period: November 1, 2020 – January 31, 2021

The dataset contains information about:
- Session dates and IDs
- Countries and continents
- Devices, browsers, and operating systems
- Traffic sources and channels
- Registered users and subscription statuses
- Product categories, names, and prices

## Tools & Technologies

- **SQL (Google BigQuery)** – data extraction and joining multiple tables.
- **Python** – data processing, analysis, and visualization.
- **Pandas** – data manipulation and exploratory analysis.
- **Matplotlib** – data visualization.
- **SciPy** – statistical tests and correlation analysis.
- **Statsmodels** – statistical hypothesis testing.
- **Tableau** – interactive dashboard development.

## Analysis Process

### 1. Data Extraction

- Connected Google Colab to Google BigQuery.
- Retrieved data using SQL queries.
- Combined multiple tables using LEFT JOIN.
- Loaded the resulting dataset into a Pandas DataFrame.

### 2. Data Validation and Preparation

- Examined dataset structure and data types.
- Checked missing values and their distribution.
- Identified unique values and duplicate records.
- Converted date columns to datetime format.
- Investigated missing values to determine whether they required treatment.

### 3. Exploratory Data Analysis (EDA)

Analyzed sales performance across several dimensions:

- **Geography:** sales by continents and countries.
- **Product categories:** top-performing categories by sales.
- **Devices:** sales distribution across desktop, mobile, and tablet.
- **Traffic sources and channels:** contribution of different acquisition channels.
- **Registered users:** email verification and subscription status.
- **Newsletter subscriptions:** comparison of sales and orders between subscribed and unsubscribed users.

### 4. Sales Trend Analysis

- Examined daily sales dynamics.
- Compared sales trends across continents.
- Analyzed sales by traffic channels.
- Investigated sales distribution across device types.
- Identified periods of significant fluctuations.

### 5. Aggregated Analysis

Created summary tables to compare:
- Sessions by traffic channel and device.
- Sales by product category and continent.
- Sessions and sales across the top five countries.

### 6. Statistical Analysis

Applied statistical methods to investigate relationships and differences between business metrics.

**Correlation analysis:**
- Pearson correlation between sessions and sales.
- Relationships between sales across continents.
- Relationships between sales across traffic channels.
- Relationships between sales across product categories.
- Correlation between sessions and sales by device type.

**Hypothesis testing:**
- Shapiro–Wilk test for normality.
- Wilcoxon signed-rank test.
- Friedman test.
- Z-test for two proportions.
- Chi-square test of independence.
- Mann–Whitney U test.

## Key Findings

- The Americas generated the largest sales volume among the analyzed continents.
- Sofas & armchairs was the leading product category by total sales, followed by Chairs and Beds.
- Desktop devices accounted for 59.00% of sales, while mobile devices accounted for 38.73%.
- Organic Search was the leading traffic channel by sales contribution.
- Newsletter subscribers generated a higher total sales volume and more orders than unsubscribed users.
- Sales showed considerable daily fluctuations, with no clear and consistent seasonal pattern during the analyzed period.
- A strong positive correlation was identified between the number of sessions and total sales.
- Statistical tests revealed significant differences in several analyzed groups, while some comparisons showed no statistically significant differences.

## Tableau Dashboard

An interactive dashboard was created in Tableau to present the main sales metrics and analytical findings.

**[View Tableau Dashboard](https://public.tableau.com/app/profile/danyyl.ponedilok/viz/E-commerceSalesAnalytics_17900183912290/E-commerceSalesOverview)**

## Project Structure

```text
ecommerce-sales-analysis/
│
├── README.md
└── sales-data-analysis.ipynb
```

## How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Install the required Python libraries if necessary.
3. Authenticate your Google account to access BigQuery.
4. Make sure you have the required permissions to access the source dataset.
5. Run the notebook cells sequentially to reproduce the analysis.

**Note:** The data is retrieved directly from Google BigQuery. Access to the source tables depends on the permissions of the Google account.
