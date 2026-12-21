# 🛍️ Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring customer purchasing patterns, product preferences, spending behavior, and subscription trends using **Python, PostgreSQL, SQL, and Power BI**.

## 📌 Project Overview

This project analyzes 3,900 customer purchase records to uncover meaningful business insights and understand customer shopping behavior.

The project follows a complete analytics workflow, from data cleaning and exploratory analysis to SQL-based business analysis and interactive dashboard development.

## 🎯 Project Objectives

- Analyze customer purchasing and spending patterns.
- Identify revenue trends across gender and age groups.
- Discover top-rated and frequently purchased products.
- Examine discount usage and shipping preferences.
- Compare subscriber and non-subscriber behavior.
- Segment customers based on purchase history.
- Build an interactive Power BI dashboard.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploratory analysis |
| Pandas | Data manipulation and transformation |
| PostgreSQL | Database storage and SQL analysis |
| pgAdmin | Database management |
| Power BI | Interactive dashboard development |
| Jupyter Notebook | Python development environment |

## 📂 Project Structure

```text
customer-shopping-behavior-analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── main.ipynb
│
├── sql/
│   └── customer_behavior_postgres_queries.sql
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   └── Customer_Shopping_Behavior_Analysis_Project_Report.pdf
│
└── README.md
```

## 📊 Dataset Information

- **Total Records:** 3,900
- **Original Columns:** 18
- **Domain:** Retail and Customer Analytics

The dataset includes customer demographics, purchase details, product categories, payment methods, shipping types, discounts, subscriptions, and review ratings.

### Data Preparation

The following preprocessing steps were performed using Python:

1. Loaded and explored the dataset using Pandas.
2. Identified 37 missing values in the Review Rating column.
3. Imputed missing ratings using category-wise median values.
4. Standardized column names into snake_case format.
5. Created an `age_group` feature.
6. Created a `purchase_frequency_days` feature.
7. Removed the redundant `promo_code_used` column.
8. Loaded the cleaned dataset into PostgreSQL.

## 🗄️ SQL Business Analysis

Ten business questions were explored using PostgreSQL:

1. Revenue comparison by gender.
2. Identification of high-spending discount users.
3. Top five products by average review rating.
4. Average purchase amount by shipping type.
5. Subscriber versus non-subscriber spending.
6. Products with the highest discount rates.
7. Customer segmentation into New, Returning, and Loyal.
8. Top three products within each category.
9. Repeat buyers and subscription status.
10. Revenue contribution by age group.

## 📈 Key Findings

| Analysis | Key Finding |
|---|---|
| Revenue by Gender | Male customers generated higher total revenue |
| Top Rated Product | Gloves (3.86 average rating) |
| Shipping Comparison | Express average purchase: $60.48 |
| Largest Customer Segment | Loyal customers: 3,116 |
| Top Revenue Age Group | Young Adults: $62,143 |
| Highest Discount Rate | Hats: 50% |

## 📊 Power BI Dashboard

An interactive Power BI dashboard was developed to visualize customer shopping behavior.

### Dashboard Features

- Customer count and revenue KPI cards.
- Average purchase amount and review rating.
- Customer subscription distribution.
- Revenue by product category.
- Sales by product category.
- Revenue by age group.
- Sales by age group.
- Interactive slicers for subscription status, gender, category, and shipping type.

The dashboard uses a blue-and-white corporate theme.

## 💡 Business Recommendations

- Improve subscription programs through exclusive benefits and offers.
- Introduce loyalty rewards for repeat customers.
- Review discount policies to balance sales and profitability.
- Promote top-rated and frequently purchased products.
- Target high-revenue customer groups with personalized marketing.
- Evaluate customer preferences for different shipping options.

## 🚀 Project Workflow

```text
Raw Customer Dataset
        ↓
Python Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
PostgreSQL Database
        ↓
SQL Business Analysis
        ↓
Power BI Dashboard
        ↓
Business Insights & Recommendations
```

## 📄 Project Report

The detailed project report covers:

- Project overview and dataset summary.
- Python data preparation.
- SQL business analysis and findings.
- Power BI dashboard development.
- Business recommendations and conclusion.

See the PDF in the `report/` folder.

## 🔒 Data and Security

Database credentials and private connection details should not be included in this repository. Use environment variables or a local configuration file for database credentials.

## 👨‍💻 Author

**Your Name**

Data Analytics | Python | SQL | Power BI

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
