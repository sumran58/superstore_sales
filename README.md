# Retail Sales Analytics using PySpark and Spark SQL (Databricks)

## Project Overview

This project is a **practice data engineering and analytics project** built to understand how to work with **PySpark, Spark SQL, and Databricks** for analyzing retail sales data.

The goal of the project is to simulate a real-world business requirement where stakeholders want to track important **sales and customer metrics** from a retail dataset.

The project demonstrates:

* Data ingestion using PySpark
* Data cleaning and transformation
* Querying using Spark SQL
* Basic data pipeline logic
* Business metric generation for analytics dashboards

---

# Business Problem

A retail company wants to analyze its **Superstore sales dataset** to understand business performance.

Stakeholders want to track the following metrics:

1. Total number of customers
2. Total number of orders
3. Total sales
4. Total profit
5. Top sales by country
6. Most profitable region and country
7. Top sales product categories
8. Top 10 sub-category products by sales
9. Most ordered products based on quantity
10. Top customers based on sales and city

The dashboard or notebook should also support **weekly and monthly refresh logic**.

---

# Project Architecture

Business Requirement
⬇
Data Team Analysis
⬇
Data Understanding
⬇
Data Processing using PySpark & Spark SQL
⬇
Analytics Queries
⬇
Dashboard / Insights

---

# Tech Stack

| Technology  | Purpose                 |
| ----------- | ----------------------- |
| Databricks  | Development environment |
| PySpark     | Data processing         |
| Spark SQL   | Analytical queries      |
| CSV Dataset | Input data source       |
| Python      | Data transformation     |

---

# Dataset

Dataset used: **Superstore Retail Sales Dataset**

Important columns used in analysis:

* Order_ID
* Order_Date
* Customer_ID
* Customer_Name
* Product_Name
* Category
* Sub_Category
* Sales
* Quantity
* Profit
* Country
* Region

---

# Data Processing Steps

## 1 Data Ingestion

The dataset is loaded from storage into a Spark DataFrame.

Example:

```python
df = spark.read.csv("superstore.csv", header=True, inferSchema=True)
```

---

## 2 Data Cleaning

Performed the following transformations:

* Converted **Order_Date to Date format**
* Casted numeric columns like:

  * Sales
  * Quantity
  * Discount
  * Profit
* Renamed inconsistent column names

Example:

```python
df = df.withColumn("Order_Date", try_to_date(col("Order_Date"), "yyyy-MM-dd"))
```

---

## 3 Creating Temporary View

The DataFrame is converted into a **Spark SQL temporary view** to run SQL queries.

```python
df.createOrReplaceTempView("sample")
```

---

# Business Metrics Implementation

## 1 Total Customers

```sql
SELECT COUNT(DISTINCT Customer_ID)
FROM sample
```

---

## 2 Total Orders

```sql
SELECT COUNT(DISTINCT Order_ID)
FROM sample
```

---

## 3 Total Sales and Profit

```sql
SELECT SUM(Sales) AS total_sales,
       SUM(Profit) AS total_profit
FROM sample
```

---

## 4 Sales by Country

```sql
SELECT SUM(Sales), Country
FROM sample
GROUP BY Country
```

---

## 5 Most Profitable Region

```sql
SELECT SUM(Sales) AS sales, Country, Region
FROM sample
GROUP BY Country, Region
ORDER BY sales DESC
```

---

## 6 Top Sales Category

```sql
SELECT SUM(Sales) AS sales, Category
FROM sample
GROUP BY Category
ORDER BY sales DESC
```

---

## 7 Top 10 Sub Categories

```sql
SELECT SUM(Sales) AS sales, Sub_Category
FROM sample
GROUP BY Sub_Category
ORDER BY sales DESC
LIMIT 10
```

---

## 8 Most Ordered Products

```sql
SELECT SUM(Quantity), Product_Name
FROM sample
GROUP BY Product_Name
ORDER BY 1 DESC
```

---

## 9 Top Customers

```sql
SELECT SUM(Sales) AS sales_per_customer, Customer_Name
FROM sample
GROUP BY Customer_Name
ORDER BY sales_per_customer DESC
```

---

# Time-Based Filtering

The project includes **parameterized filtering using widgets in Databricks** to support:

* Weekly analysis
* Monthly analysis

Example:

```python
dbutils.widgets.dropdown("time_period","Weekly",['Weekly','Monthly'])
```

Based on the selected time period, the system dynamically calculates the **start and end dates** and filters the data accordingly.

---

# Learning Outcomes

This project helped in understanding:

* PySpark DataFrame operations
* Spark SQL analytics
* Databricks notebook workflows
* Data transformation techniques
* Building business queries for analytics
* Time-based filtering using widgets
* Real-world data engineering thinking

---

# Future Improvements

Possible enhancements:

* Build a **Delta Lake data pipeline**
* Add **Bronze → Silver → Gold architecture**
* Automate jobs using **Databricks Workflows**
* Create **Power BI or Tableau dashboards**
* Add **data validation checks**

---

# Author

This is a **practice project created to learn Data Engineering concepts using PySpark and Databricks**.

Built for learning purposes to understand how business problems are translated into **data pipelines and analytical queries**.
