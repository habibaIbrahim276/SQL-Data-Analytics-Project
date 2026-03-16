# SQL Sales Data Analytics Project

## Overview

This project demonstrates how SQL can be used to explore, analyze, and generate business insights from sales data.
The analysis focuses on identifying sales trends, evaluating product performance, understanding category contributions, and analyzing customer purchasing behavior.

The goal is to simulate real-world data analysis tasks performed by **Data Analysts and Business Intelligence professionals**, using structured SQL queries to answer key business questions.

---

# Business Questions Addressed

This analysis focuses on answering important business questions such as:

* How do sales evolve over time?
* What is the cumulative growth of sales month by month?
* Which products perform better compared to their historical averages?
* Which product categories contribute the most to overall sales?
* How can customers be segmented based on their purchasing behavior?
* What key metrics describe customer purchasing patterns?

---

# Dataset Description

The dataset represents transactional sales data containing information about:

* Customers
* Orders
* Products
* Sales transactions
* Order dates
* Product categories
* Quantities and revenue

This structure enables the analysis of both **product performance** and **customer behavior**.

---

# Project Structure

```
sql-data-analytics-project
│
├── datasets
│   └── sales_data.csv
│
├── sql
│   ├── database_exploration.sql
│   ├── measures_and_metrics.sql
│   ├── time_analysis.sql
│   ├── cumulative_analysis.sql
│   ├── performance_analysis.sql
│   ├── part_to_whole_analysis.sql
│   ├── data_segmentation.sql
│   └── customer_report.sql
│
└── README.md
```

---

# Analytical Techniques Used

This project demonstrates several common analytical techniques used in data analysis.

### 1. Time-Based Analysis

Analyze sales performance over time to identify trends, seasonality, and business growth patterns.

Examples:

* Monthly sales trends
* Sales performance over time

---

### 2. Cumulative Analysis

Calculate the cumulative growth of sales over time to measure business expansion.

Key metrics:

* Monthly sales
* Running total of sales

---

### 3. Product Performance Analysis

Evaluate product performance by comparing yearly sales to:

* The product's average sales performance
* The previous year's sales

This helps identify:

* High-performing products
* Declining product trends
* Growth opportunities

---

### 4. Part-to-Whole Analysis

Determine which product categories contribute the most to total sales revenue.

This helps businesses understand:

* Which categories drive revenue
* Which categories have growth potential

---

### 5. Data Segmentation

#### Product Segmentation

Products are grouped into cost ranges to analyze how products are distributed across price levels.

Example segments:

* Low-cost products
* Mid-range products
* High-cost products

#### Customer Segmentation

Customers are grouped based on their purchasing history and total spending.

Segments:

**VIP Customers**

* At least 12 months of purchasing history
* Total spending greater than 5000

**Regular Customers**

* At least 12 months of purchasing history
* Total spending less than or equal to 5000

**New Customers**

* Customer lifespan less than 12 months

This segmentation helps businesses identify their most valuable customers.

---

# Customer Analytics Report

A comprehensive customer-level report was built to consolidate key metrics and behavioral insights.

### Customer Information

* Customer name
* Age
* Transaction details

### Aggregated Metrics

For each customer, the following metrics were calculated:

* Total number of orders
* Total sales generated
* Total quantity purchased
* Number of distinct products purchased
* Customer lifespan (in months)

---

### Key Performance Indicators (KPIs)

The analysis also calculates several important customer KPIs:

**Recency**
Number of months since the customer's last order.

**Average Order Value (AOV)**
Average revenue generated per order.

**Average Monthly Spend**
Average customer spending per month.

These KPIs help measure customer engagement and purchasing behavior.

---

# SQL Concepts Demonstrated

This project showcases several important SQL concepts used in real-world analytics:

* Aggregations
* Window Functions
* Grouping and Filtering
* Date-based analysis
* Running totals
* Segmentation logic
* Business KPI calculations

---

# Tools & Technologies

* SQL
* Relational Databases
* Data Analytics
* GitHub

Supported SQL environments include:

* SQL Server
* PostgreSQL
* MySQL

---

# Key Skills Demonstrated

* Data Exploration
* Business Data Analysis
* Customer Analytics
* Product Performance Analysis
* Data Segmentation
* KPI Development
* Analytical SQL

---

# Future Improvements

Possible extensions for this project include:

* Building an interactive dashboard using Power BI or Tableau
* Automating data pipelines for analysis updates
* Adding additional customer behavioral metrics
* Expanding the dataset with more business scenarios

---

# Author

Habiba Ebrahim
Aspiring Data Analyst | Data Engineering Enthusiast
