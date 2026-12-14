<div align="center">

# 🛍️ Customer Shopping Behavior Analysis

### An End-to-End Data Analytics Project using Python and Microsoft SQL Server

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=for-the-badge&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

![Status](https://img.shields.io/badge/Project_Status-Completed-success?style=flat-square)
![Rows](https://img.shields.io/badge/Dataset-3900_Rows-blue?style=flat-square)
![SQL](https://img.shields.io/badge/SQL_Queries-10-orange?style=flat-square)
![Analysis](https://img.shields.io/badge/Domain-Retail_Analytics-purple?style=flat-square)

*Transforming raw customer shopping data into actionable business insights through data cleaning, transformation, and SQL analysis.*

</div>

---

## 📌 Project Overview

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories.

The objective is to uncover meaningful insights into customer spending patterns, purchasing preferences, subscription behavior, discount usage, and customer loyalty.

The project demonstrates an end-to-end data analytics workflow, starting from raw data extraction and preprocessing using Python, followed by loading the transformed data into Microsoft SQL Server and performing business analysis using SQL.

---

## 🎯 Project Objectives

- 🔹 Analyze customer purchasing and spending patterns.
- 🔹 Identify high-performing products and categories.
- 🔹 Understand the relationship between discounts and purchasing behavior.
- 🔹 Compare subscribers and non-subscribers.
- 🔹 Segment customers based on their purchase history.
- 🔹 Analyze revenue contribution across different age groups.
- 🔹 Generate data-driven business recommendations.

---

## 📊 Key Performance Indicators (KPIs)

<div align="center">

![Revenue](https://img.shields.io/badge/Total_Revenue-%24233%2C081-2EA44F?style=for-the-badge)
![Customers](https://img.shields.io/badge/Total_Customers-3%2C900-0078D4?style=for-the-badge)
![Average](https://img.shields.io/badge/Avg_Purchase-%2459.76-FF8C00?style=for-the-badge)

![Subscribers](https://img.shields.io/badge/Subscribers-1%2C053-8A2BE2?style=for-the-badge)
![Loyal](https://img.shields.io/badge/Loyal_Customers-3%2C116-008B8B?style=for-the-badge)
![Repeat](https://img.shields.io/badge/Repeat_Buyers-3%2C476-DC143C?style=for-the-badge)

</div>

| 📈 Metric | 🔢 Value |
|:---|---:|
| 💰 Total Revenue | **$233,081** |
| 👥 Total Customers | **3,900** |
| 🛒 Average Purchase Amount | **$59.76** |
| ⭐ Loyal Customers | **3,116** |
| 📩 Total Subscribers | **1,053** |
| 📊 Subscription Rate | **27%** |
| 🔄 Repeat Buyers | **3,476** |
| 🏷️ Above-Average Discounted Purchases | **839** |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|:---|:---|
| 🐍 **Python** | Data processing and transformation |
| 🐼 **Pandas** | Data cleaning and exploratory data analysis |
| 🔢 **NumPy** | Numerical operations |
| 📓 **Jupyter Notebook** | Interactive data analysis |
| 🗄️ **Microsoft SQL Server** | Data storage and business analysis |
| 📝 **T-SQL** | Analytical queries and aggregations |
| 🔗 **SQLAlchemy** | Python-to-database integration |
| ⚙️ **PyODBC** | SQL Server database connectivity |
| 💻 **SSMS** | SQL query execution and result analysis |

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["📁 Raw CSV Dataset"] --> B["🐍 Python & Pandas"]
    B --> C["🔍 Exploratory Data Analysis"]
    C --> D["🧹 Data Cleaning"]
    D --> E["⚙️ Data Transformation"]
    E --> F["🔗 SQLAlchemy & PyODBC"]
    F --> G[("🗄️ Microsoft SQL Server")]
    G --> H["📝 SQL Business Analysis"]
    H --> I["📊 Business Insights"]
    I --> J["📄 Final Project Report"]

    style A fill:#FFD700,stroke:#DAA520,color:#000
    style B fill:#3776AB,stroke:#1E4D70,color:#fff
    style C fill:#8E44AD,stroke:#6C3483,color:#fff
    style D fill:#16A085,stroke:#117864,color:#fff
    style E fill:#E67E22,stroke:#CA6F1E,color:#fff
    style F fill:#2E86C1,stroke:#21618C,color:#fff
    style G fill:#CC2927,stroke:#922B21,color:#fff
    style H fill:#6C5CE7,stroke:#4834D4,color:#fff
    style I fill:#27AE60,stroke:#1E8449,color:#fff
    style J fill:#2C3E50,stroke:#17202A,color:#fff
```

This project follows the **ETL (Extract, Transform, Load)** approach.

| Stage | Description |
|:---|:---|
| 📥 **Extract** | Extracted raw customer shopping data from a CSV file. |
| ⚙️ **Transform** | Cleaned, standardized, and transformed the data using Python and Pandas. |
| 📤 **Load** | Loaded the transformed dataset into Microsoft SQL Server using SQLAlchemy. |
| 🔍 **Analyze** | Executed SQL queries to answer business questions and generate insights. |

---

## 📂 Dataset Information

| Property | Description |
|:---|:---|
| 📁 File Format | CSV |
| 📏 Total Rows | 3,900 |
| 📐 Original Columns | 18 |
| ❌ Missing Values | 37 in Review Rating |
| 🏪 Business Domain | Retail and Customer Analytics |

### 📋 Dataset Features

| Category | Columns |
|:---|:---|
| 👤 Customer Demographics | Customer ID, Age, Gender, Location |
| 🛍️ Purchase Information | Item Purchased, Category, Purchase Amount |
| 🎨 Product Attributes | Size, Color, Season |
| ⭐ Customer Feedback | Review Rating |
| 🚚 Shipping Information | Shipping Type |
| 💳 Payment Information | Payment Method |
| 🏷️ Promotional Information | Discount Applied, Promo Code Used |
| 🔄 Customer Behavior | Previous Purchases, Frequency of Purchases |
| 📩 Subscription | Subscription Status |

---

## 🐍 Phase 1 — Data Cleaning & Transformation

### 1️⃣ Data Extraction

Imported the raw CSV dataset into a Pandas DataFrame.

### 2️⃣ Exploratory Data Analysis (EDA)

Performed initial exploration to understand the dataset structure, data types, statistical distribution, and missing values.

```python
df.head()
df.shape
df.info()
df.describe()
df.isnull().sum()
```

### 3️⃣ Missing Value Treatment

Identified 37 missing values in the `Review Rating` column.

Replaced missing values using the median review rating of the corresponding product category.

### 4️⃣ Column Standardization

Converted column names into snake_case format to improve readability and simplify SQL queries.

| Before | After |
|:---|:---|
| Customer ID | `customer_id` |
| Item Purchased | `item_purchased` |
| Purchase Amount (USD) | `purchase_amount` |
| Review Rating | `review_rating` |
| Subscription Status | `subscription_status` |
| Discount Applied | `discount_applied` |

### 5️⃣ Feature Engineering

Created additional features to support customer segmentation and purchasing behavior analysis.

| New Feature | Description |
|:---|:---|
| `age_group` | Categorized customers into different age groups. |
| `purchase_frequency_days` | Converted purchase frequency into numerical days. |

### 6️⃣ Data Consistency Check

- Verified the relationship between `discount_applied` and `promo_code_used`.
- Identified redundant information.
- Removed the redundant `promo_code_used` column.

### 7️⃣ Database Integration

Established a connection between Python and Microsoft SQL Server using SQLAlchemy and PyODBC.

Loaded the cleaned and transformed DataFrame into the SQL Server database for further analysis.

| Database Property | Value |
|:---|:---|
| Database Engine | Microsoft SQL Server |
| Database Name | `customer_behaviour` |
| Table Name | `customer` |
| Connection Library | SQLAlchemy |
| Database Driver | PyODBC |

---

## 🗄️ Phase 2 — SQL Business Analysis

Performed SQL analysis to answer 10 business questions related to customer purchasing behavior.

### 🔵 Q1. What is the total revenue generated by male and female customers?

| Gender | Total Revenue |
|:---|---:|
| Male | $157,890 |
| Female | $75,191 |
| **Total** | **$233,081** |

💡 **Insight:** Male customers contributed approximately 67.74% of total revenue, while female customers contributed 32.26%.

---

### 🟢 Q2. Which customers used a discount but still spent more than the average purchase amount?

| Metric | Result |
|:---|---:|
| Above-average discounted purchases | 839 |
| Overall average purchase amount | $59.76 |

💡 **Insight:** A total of 839 purchases involved discounts while exceeding the overall average purchase amount.

---

### 🟣 Q3. Which are the top 5 products with the highest average review ratings?

| Product | Average Review Rating |
|:---|---:|
| 🧤 Gloves | 3.9 |
| 👡 Sandals | 3.8 |
| 🥾 Boots | 3.8 |
| 🎩 Hat | 3.8 |
| 👗 Skirt | 3.8 |

💡 **Insight:** Gloves achieved the highest displayed average review rating among the five products.

---

### 🟠 Q4. How does the average purchase amount differ between Standard and Express shipping?

| Shipping Type | Average Purchase Amount |
|:---|---:|
| Standard | $58 |
| Express | $60 |

💡 **Insight:** Express shipping customers recorded a higher average purchase amount in the SQL output.

---

### 🔴 Q5. Do subscribers spend more than non-subscribers?

| Subscription Status | Customers | Displayed Avg. Spend | Total Revenue |
|:---|---:|---:|---:|
| Yes | 1,053 | $59 | $62,645 |
| No | 2,847 | $59 | $170,436 |
| **Total** | **3,900** | | **$233,081** |

💡 **Insight:** Both groups displayed an average spend of $59 in the SQL output. Non-subscribers generated higher total revenue because of their larger customer base.

---

### 🟡 Q6. Which 5 products have the highest percentage of purchases made using discounts?

| Rank | Product | Discount Usage Rate |
|:---:|:---|---:|
| 🥇 | Hat | 50.00% |
| 🥈 | Sneakers | 49.66% |
| 🥉 | Coat | 49.07% |
| 4 | Sweater | 48.17% |
| 5 | Pants | 47.37% |

💡 **Insight:** Hats had the highest discount usage rate, with half of all hat purchases involving a discount.

---

### 🟢 Q7. How are customers distributed across New, Returning, and Loyal segments?

| Customer Segment | Customers | Percentage |
|:---|---:|---:|
| 🟢 Loyal | 3,116 | 79.90% |
| 🟡 Returning | 701 | 17.97% |
| 🔵 New | 83 | 2.13% |
| **Total** | **3,900** | **100%** |

```mermaid
pie showData
    title Customer Segmentation
    "Loyal" : 3116
    "Returning" : 701
    "New" : 83
```

💡 **Insight:** Approximately 80% of customers belong to the loyal customer segment, making customer retention an important business priority.

---

### 🔵 Q8. What are the top 3 most purchased products within each category?

| Category | Rank | Product | Total Orders |
|:---|:---:|:---|---:|
| Accessories | 1 | Jewelry | 171 |
| Accessories | 2 | Belt | 161 |
| Accessories | 3 | Sunglasses | 161 |
| Clothing | 1 | Blouse | 171 |
| Clothing | 2 | Pants | 171 |
| Clothing | 3 | Shirt | 169 |
| Footwear | 1 | Sandals | 160 |
| Footwear | 2 | Shoes | 150 |
| Footwear | 3 | Sneakers | 145 |
| Outerwear | 1 | Jacket | 163 |
| Outerwear | 2 | Coat | 161 |

💡 **Insight:** Jewelry, Blouses, and Pants recorded the highest order counts among the listed products, with 171 orders each.

---

### 🟣 Q9. Are repeat buyers more likely to subscribe?

| Subscription Status | Repeat Buyers |
|:---|---:|
| Yes | 958 |
| No | 2,518 |
| **Total** | **3,476** |

| Customer Group | Subscription Rate |
|:---|---:|
| More than 5 previous purchases | 27.56% |
| 5 or fewer previous purchases | 22.41% |

💡 **Insight:** Customers with more than five previous purchases had a higher observed subscription rate, indicating a potential opportunity for targeted subscription campaigns.

---

### 🟠 Q10. What is the revenue contribution of each age group?

| Age Group | Total Revenue |
|:---|---:|
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |
| **Total** | **$233,081** |

💡 **Insight:** Young Adults generated the highest revenue among all age groups, followed by Middle-aged customers.

---

## 🧠 SQL Concepts Applied

The project covers several fundamental and intermediate SQL concepts.

| SQL Concept | Application |
|:---|:---|
| `SELECT` | Data retrieval |
| `WHERE` | Conditional filtering |
| `GROUP BY` | Customer and product-level aggregation |
| `ORDER BY` | Sorting analytical results |
| `SUM()` | Revenue calculation |
| `AVG()` | Average spending and review ratings |
| `COUNT()` | Customer and transaction counts |
| `CASE WHEN` | Customer segmentation |
| `TOP` | Identifying top-performing products |
| Subqueries | Comparing purchases against overall averages |
| CTEs | Organizing multi-step analytical queries |
| Window Functions | Ranking products within categories |
| `PARTITION BY` | Category-wise calculations |
| `ROUND()` | Numerical formatting |

---

## 💡 Key Business Insights

- 💰 The business generated **$233,081** in total revenue.
- 👨 Male customers contributed approximately **67.74%** of revenue.
- ⭐ Approximately **79.90%** of customers were classified as loyal.
- 📩 Only **27%** of customers were subscribers.
- 🧤 Gloves achieved the highest displayed average review rating of **3.9**.
- 🏷️ Hats recorded the highest discount usage rate of **50%**.
- 🚚 Express shipping customers displayed higher average spending.
- 👥 Young Adults generated the highest revenue of **$62,143**.
- 🔄 Repeat buyers had a higher observed subscription rate than other customers.

---

## 🚀 Business Recommendations

### 📩 1. Improve Subscription Adoption

Introduce exclusive benefits, personalized offers, and subscription incentives to encourage eligible non-subscribers to subscribe.

### ⭐ 2. Strengthen Customer Loyalty

Implement loyalty rewards and personalized engagement strategies to encourage returning customers to become loyal customers.

### 🏷️ 3. Optimize Discount Strategies

Evaluate products with high discount usage and analyze their profitability before expanding promotional campaigns.

### 🛍️ 4. Improve Product Positioning

Promote highly rated and frequently purchased products through featured listings and targeted marketing campaigns.

### 🎯 5. Personalize Marketing Campaigns

Develop age-specific marketing campaigns, particularly for Young Adults and Middle-aged customers.

### 🚚 6. Evaluate Shipping Incentives

Test Express shipping incentives and measure their impact on purchase amounts and profitability.

---

## ⚙️ How to Run This Project

### Step 1 — Download the Repository

Clone or download this repository to your local machine.

### Step 2 — Install Required Libraries

```bash
pip install pandas numpy sqlalchemy pyodbc jupyter
```

### Step 3 — Create the SQL Server Database

Open SQL Server Management Studio (SSMS) and execute the following query.

```sql
CREATE DATABASE customer_behaviour;
GO

USE customer_behaviour;
GO
```

### Step 4 — Execute the Python Notebook

- Import the raw CSV dataset.
- Perform exploratory data analysis.
- Handle missing values.
- Standardize column names.
- Perform feature engineering.
- Configure the SQL Server connection.
- Load the transformed data into SQL Server.

### Step 5 — Validate the Loaded Data

```sql
SELECT
    COUNT(*) AS Total_Customers,
    SUM(purchase_amount) AS Total_Revenue,
    ROUND(
        AVG(CAST(purchase_amount AS DECIMAL(10,2))),
        2
    ) AS Average_Purchase_Amount
FROM customer;
```

**Expected Output**

| Total_Customers | Total_Revenue | Average_Purchase_Amount |
|---:|---:|---:|
| 3900 | 233081 | 59.76 |

### Step 6 — Execute SQL Business Queries

Open the SQL script in SSMS and execute the analytical queries to reproduce the business findings.

---

## 📚 Skills Demonstrated

✅ Data Extraction  
✅ Data Cleaning  
✅ Data Transformation  
✅ Exploratory Data Analysis (EDA)  
✅ Feature Engineering  
✅ Missing Value Treatment  
✅ ETL Workflow Development  
✅ Python and SQL Integration  
✅ Relational Database Management  
✅ SQL Analytical Queries  
✅ Customer Segmentation  
✅ Business Problem Solving  
✅ Data-Driven Decision Making  
✅ Technical Documentation  

---

## 📄 Project Deliverables

- 📁 Raw Customer Shopping Dataset
- 📓 Python Jupyter Notebook
- 📝 Microsoft SQL Server Query Script
- 📊 SQL Analysis Results
- 📑 Final Project Report
- 📖 Project Documentation

---

## 🔮 Future Enhancements

- Automate the ETL workflow.
- Implement incremental data loading.
- Introduce automated data quality checks.
- Develop a dimensional data model using fact and dimension tables.
- Implement workflow orchestration using Apache Airflow.
- Explore cloud-based data engineering using Microsoft Azure.

---

## 🙏 Acknowledgements

This project was inspired by [Amlan Mohanty's Customer Shopping Behavior Analysis Project](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI).

This implementation focuses on Python-based data transformation, ETL workflows, Microsoft SQL Server integration, and SQL-driven business analysis.

---

## 👨‍💻 About Me

### Syed Althaf

🎓 B.Tech Computer Science Engineering (AI & ML) — SR University

💼 Aspiring Data Engineer

Passionate about data engineering, ETL pipelines, database management, cloud computing, and transforming raw data into meaningful business insights.

### 🏆 Microsoft Certifications

![AZ-900](https://img.shields.io/badge/AZ--900-Azure_Fundamentals-0078D4?style=for-the-badge)
![DP-900](https://img.shields.io/badge/DP--900-Azure_Data_Fundamentals-0089D6?style=for-the-badge)
![AI-900](https://img.shields.io/badge/AI--900-Azure_AI_Fundamentals-5C2D91?style=for-the-badge)

### 🤝 Connect With Me

[![GitHub](https://img.shields.io/badge/GitHub-Syed_Althaf-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/syedalthaf45)

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

**Built with Python, SQL, and a passion for Data Engineering.**

</div>
