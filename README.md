# 🛍️ Customer Shopping Behavior Analysis
## 📌 Project Overview

This project presents an end-to-end analysis of customer shopping behavior using retail transaction data. The goal is to extract actionable business insights related to customer purchasing patterns, product performance, subscription impact, and revenue drivers by leveraging Python, SQL, and Power BI.

The project follows a real-world data analytics workflow, starting from raw data preparation and ending with an interactive business dashboard.


## 🎯 Business Problem

Retail businesses collect large volumes of transactional data, but without proper analysis, it is difficult to understand customer behavior, identify high-value segments, and evaluate the effectiveness of discounts and subscriptions.
This project addresses these challenges by transforming raw customer data into meaningful insights that support data-driven decision-making.


## 📊 Dataset Description

- Records: ~3,900 customer transactions
- Features: 18 columns
  
Data Includes:

- Customer demographics (age, gender, location, subscription status)
- Purchase details (category, item, purchase amount, season)
- Behavioral metrics (discount usage, review ratings, purchase frequency, shipping type)
Minor missing values were observed in the review rating field and handled during data preprocessing.
---

## 🛠️ Tools & Technologies

- Python: Pandas, NumPy (data cleaning & EDA)
- MySQL: Structured data analysis using SQL
- Power BI: Interactive dashboard and visual analytics
- Jupyter Notebook
- GitHub: Version control and project hosting
---

## 🔄 Project Workflow

- Loaded raw CSV data into Python using Pandas
- Cleaned and standardized the dataset
- Performed exploratory data analysis (EDA)
- Engineered additional features for deeper insights
- Loaded cleaned data into MySQL
- Executed SQL queries to answer business questions
- Visualized insights using Power BI dashboards
---

## 🧹 Exploratory Data Analysis (Python & Pandas)

- Loaded and inspected dataset structure and summary statistics
- Handled missing values in review ratings using category-level median imputation
- Standardized column names using snake_case
- Created derived features such as age groups and normalized purchase frequency
-Removed redundant promotional fields after consistency checks
-Exported the cleaned dataset to MySQL for further analysis
---

## 🗄️ Data Analysis Using MySQL

 SQL queries were used to analyze:
-Revenue contribution by gender and age group
-High-spending customers using discounts
-Subscription vs non-subscription spending behavior
-Top-rated and frequently purchased products
-Customer segmentation (New, Returning, Loyal)
-Impact of shipping type and discounts on purchase value
This step simulated real-world business reporting using relational databases.

## 📈 Power BI Dashboard

An interactive Power BI dashboard was developed to present insights in a business-friendly format.
Dashboard Features:
-Key KPIs: total revenue, total customers, average purchase value
-Category-wise sales and revenue analysis
-Customer behavior analysis by age group and gender
-Comparison of subscribed vs non-subscribed customers
-Evaluation of discount and shipping impact
-Interactive slicers for dynamic data exploration


## 💡 Key Insights

-Subscribed customers showed higher average spending compared to non-subscribers
-Certain product categories consistently contributed higher revenue
-Discounts influenced purchase behavior but required optimization
-Younger and middle-aged customer segments generated higher revenue
-Loyal customers contributed significantly to repeat purchases


## 📌 Business Recommendations

-Increase subscription adoption through exclusive benefits
-Strengthen customer loyalty programs for repeat buyers
-Optimize discount strategies to protect profit margins
-Promote top-rated and best-selling products
-Focus targeted marketing on high-revenue customer segments


## 🚀 Future Enhancements

-Build predictive models for customer segmentation
-Automate data refresh and reporting
-Expand analysis with time-series and cohort analysis

📂 Repository Structure
```
Customer-Shopping-Behavior-Analysis/
│
├── customer_behavior.ipynb
├── customer_shopping_dataset.csv
├── mysql_projects.sql
├── customer_behavior_dashboard.pbix
├── Customer_Behavior_Analysis_Report.pdf
├── Customer_Shopping_Behavior_Analysis_Report.pptx
└── README.md
```

👤 Author

Navya K
Data Analyst Aspiring
