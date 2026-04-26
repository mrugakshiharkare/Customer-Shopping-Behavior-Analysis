# 🛍️ Customer Shopping Behavior Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/PostgreSQL-Data%20Analysis-blue?logo=postgresql)](https://www.postgresql.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-yellow?logo=powerbi)](https://powerbi.microsoft.com/)

## 📌 Project Overview
In a competitive retail landscape, understanding "why" and "how" customers shop is the difference between growth and stagnation. This project analyzes **3,900 transactional records** to decode consumer decision-making. 

By integrating **Python** for data engineering, **SQL** for complex business logic, and **Power BI** for visual storytelling, I’ve identified key drivers behind repeat purchases, the impact of discount strategies, and high-value customer segments. This end-to-end pipeline solves the business problem of identifying underperforming categories and optimizing marketing spend based on real-world demographics.

## 🛠️ Tech Stack
* **Data Cleaning & Engineering:** Python (Pandas, NumPy)
* **Database Management:** PostgreSQL (Relational Modeling & Window Functions)
* **Business Intelligence:** Power BI (DAX, Interactive Dashboards)
* **Documentation:** Snake_case standardization and feature engineering

## 🚀 Key Features
* **Customer Segmentation:** Classified users into *New*, *Returning*, and *Loyal* segments based on purchase frequency to enable targeted retention campaigns.
* **Revenue Optimization Logic:** SQL queries to identify "High-Spending Discount Users"—customers who spend above the average despite using promo codes.
* **Sentiment Analysis:** Automated missing data handling for review ratings, imputed using median values per product category for higher accuracy.
* **Multi-Channel Insights:** Compared revenue across genders, age groups (Young Adult to Senior), and shipping preferences.
* **Predictive Dashboarding:** An interactive Power BI report showcasing real-time KPIs like Average Purchase Amount ($59.76) and Subscription conversion rates (27%).

## 📂 Project Structure
* `data_cleaning.py`: Python script for handling nulls, binning ages, and standardizing columns.
* `business_queries.sql`: Complex SQL scripts for revenue calculation, product ranking, and loyalty analysis.
* `dashboard.pbix`: Power BI file containing the interactive Customer Behavior Dashboard.
* `report/`: Detailed business recommendations and findings.

## ⚙️ Installation & Setup
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/yourusername/shopping-behavior-analysis.git](https://github.com/yourusername/shopping-behavior-analysis.git)
    cd shopping-behavior-analysis
    ```
2.  **Environment Setup:**
    Ensure you have Python 3.8+ installed. Install dependencies:
    ```bash
    pip install pandas numpy sqlalchemy psycopg2
    ```
3.  **Database Configuration:**
    * Create a PostgreSQL database named `retail_db`.
    * Run the provided SQL scripts to set up tables and import the cleaned CSV data.

## 📊 Usage
1.  **Process Data:** Run the Python script to clean the raw dataset:
    ```bash
    python data_cleaning.py
    ```
2.  **Analyze:** Execute the SQL queries in your PostgreSQL terminal to generate business reports.
3.  **Visualize:** Open the `.pbix` file in Power BI Desktop to explore the interactive visual segments, including Revenue by Category and Sales by Age Group.

---

## 💡 Business Recommendations
Based on the data, the following strategies were proposed:
* **Incentivize Subscriptions:** Only 27% of customers are subscribers; offering "Next Day Air" as a subscriber-only perk could bridge this gap.
* **Loyalty Rewards:** 79% of customers are in the "Loyal" segment; a tiered reward system for the "Returning" group could further stabilize long-term revenue.
* **Targeted Marketing:** Focus Express Shipping promotions on "Young Adults," as they represent the highest revenue-contributing age group ($62,143).
