# Customer RFM Segmentation & Churn Analysis

**End-to-End Data Analytics Project** | SQL Server | Python | Power BI | DAX

## Project Overview

This project analyzes retail transaction data to understand customer purchasing patterns, identify high-value customer segments, and measure customer churn. SQL Server, Python, and Power BI were used to transform raw data into actionable business insights.

## Dataset

**Online Retail II – UCI Machine Learning Repository**

- 1,067,371 transactions
- Period: December 2009 – December 2011

## Tech Stack

- **SQL Server:** Data cleaning, consolidation, and transformation.
- **Python (Pandas):** RFM analysis and customer segmentation.
- **Power BI:** Interactive dashboard development.
- **DAX:** KPI calculations and business metrics.

## Project Workflow

### 1. Data Preparation – SQL Server
- Consolidated transaction records using `UNION ALL`.
- Handled duplicate records and data type inconsistencies.
- Prepared a clean dataset for analysis.

### 2. RFM Analysis – Python
- Calculated Recency, Frequency, and Monetary metrics.
- Segmented 5,881 customers into six groups.
- Identified churn using a 90-day inactivity rule.

### 3. Dashboard Development – Power BI
- Created DAX measures for Total Revenue, Total Customers, Churn %, and Average Customer Value.
- Developed interactive reports using slicers, bookmarks, and visualizations.

## Key Business Insights

- Champions represent **22% of customers** but contribute **68% of total revenue**.
- Champions average approximately **$9,169 per customer**, compared with approximately $1,900 for Loyal and At Risk customers.
- Lost is the largest segment, with **1,524 customers**, but contributes less than **4% of revenue**.
- Overall customer churn stands at **50.9%**, based on the 90-day inactivity rule.

## Dashboard Preview

### 1. Home Page

![Home Page](Dashboard/Home_Page.png)

### 2. Business Overview

![Business Overview](Dashboard/Business_Overview.png)

### 3. RFM Analysis

![RFM Analysis](Dashboard/RFM_Analysis.png)

## Dashboard Pages

- **Home Page:** Project introduction and navigation.
- **Business Overview:** Revenue, customer, and churn KPIs.
- **RFM Analysis:** Customer segments, average customer value, and country-wise performance.

## Skills Demonstrated

SQL | Data Cleaning | Data Transformation | Python | Pandas | RFM Analysis | Customer Segmentation | DAX | Power BI | Data Visualization | Business Analysis

