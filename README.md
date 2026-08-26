# Customer Behavior Data Analysis

An end-to-end data analytics project focused on understanding customer purchasing behavior, identifying sales patterns, and turning raw retail data into useful business insights.

The project covers the complete analytics workflow — from cleaning and exploring the data to SQL analysis and building an interactive Power BI dashboard.

## Project Overview

The main goal of this project was to analyze customer shopping data and answer practical business questions such as:

* Which customer groups contribute the most revenue?
* What products and categories perform best?
* How does customer behavior differ across age groups and genders?
* Which customers are more likely to purchase frequently?
* What factors are associated with higher spending?
* How can businesses use these insights to improve sales and customer retention?

To answer these questions, I worked with Python, SQL, and Power BI as part of a single end-to-end workflow.

## Tools & Technologies

* **Python** — Data cleaning, preprocessing and exploratory analysis
* **Pandas & NumPy** — Data manipulation and analysis
* **SQL** — Business analysis and querying
* **MySQL / PostgreSQL / SQL Server** — Database management
* **Power BI** — Dashboard development and visualization
* **Jupyter Notebook** — Analysis and documentation

## Project Workflow

```text
Raw Customer Data
       ↓
Data Cleaning & Preparation
       ↓
Exploratory Data Analysis
       ↓
SQL Database
       ↓
Business Analysis
       ↓
Power BI Dashboard
       ↓
Insights & Recommendations
```

## 1. Data Preparation & Exploratory Analysis

The initial dataset was examined to understand its structure, data types, missing values, and potential inconsistencies.

The Python workflow included:

* Importing the raw dataset
* Understanding the columns and data types
* Checking for missing and duplicate values
* Cleaning inconsistent data
* Converting columns into appropriate formats
* Creating useful calculated fields
* Performing exploratory analysis
* Identifying initial trends and patterns

The cleaned dataset was then prepared for further SQL analysis.

## 2. SQL Analysis

After preparing the data, it was loaded into a SQL database.

SQL was used to answer business-oriented questions rather than just perform basic queries.

Some of the analysis included:

* Revenue by product category
* Customer segmentation
* Spending patterns across age groups
* Purchase frequency
* Top-performing products
* Customer subscription behavior
* Average purchase value
* Discounts and their relationship with purchasing behavior
* Sales performance across different customer segments

The SQL queries are available in:

```text
customer_behavior_sql_queries.sql
```

## 3. Power BI Dashboard

The cleaned data and SQL analysis were used to build an interactive Power BI dashboard.

The dashboard focuses on giving a quick overview of overall business performance while also allowing individual customer segments and product categories to be explored.

### Dashboard Areas

* Total Revenue
* Total Customers
* Average Purchase Value
* Purchase Volume
* Revenue by Category
* Customer Demographics
* Subscription Status
* Purchase Frequency
* Top Products
* Customer Spending Patterns

Interactive filters allow the analysis to be explored by different customer and product attributes.

## 4. Key Insights

The analysis was used to identify patterns in customer purchasing behavior and highlight areas that could be useful for business decision-making.

Some of the questions explored through the project were:

**Customer behavior**

* Which customer segments generate the most revenue?
* Which customers purchase most frequently?

**Product performance**

* Which categories and products contribute most to sales?
* Are there products with high purchase frequency but relatively low revenue?

**Customer engagement**

* Do subscribed customers show different purchasing behavior?
* How does purchase frequency vary between customer groups?

**Business opportunities**

* Which customer segments could be targeted with personalized offers?
* Where could discounts or loyalty programs have the biggest impact?

The final recommendations were based on the patterns found during the Python, SQL and Power BI analysis.

## Project Structure

```text
Customer-Behavior-Data-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── sql/
│   └── customer_behavior_sql_queries.sql
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   └── project_report.pdf
│
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone <https://github.com/Monisha2417/Customer-Behaviour-Analysis.git>
cd Customer-Behavior-Data-Analysis
```

### 2. Run the Python Notebook

Open:

```text
Customer_Shopping_Behavior_Analysis.ipynb
```

Install the required Python libraries if needed:

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy
```

Run the notebook from beginning to end to reproduce the data cleaning and analysis.

### 3. Load the Data into SQL

Create a database and import the cleaned dataset.

Then open:

```text
customer_behavior_sql_queries.sql
```

Run the queries to reproduce the business analysis.

### 4. Open the Power BI Dashboard

Open:

```text
customer_behavior_dashboard.pbix
```

Connect it to the SQL database if required and refresh the data.

## Business Takeaways

This project helped me understand how data analysis works beyond simply writing queries or creating charts.

The main focus was on connecting the different stages of the process:

**Data → Analysis → Insights → Business Decisions**

Instead of looking at individual metrics in isolation, the project uses customer, product and purchasing information together to understand what is actually driving sales and customer behavior.

## Future Improvements

Some areas I would like to explore further:

* RFM-based customer segmentation
* Customer lifetime value prediction
* Purchase prediction using machine learning
* Customer churn analysis
* Automated Power BI refresh
* More advanced cohort analysis
* Anomaly detection for unusual purchasing patterns

## Conclusion

This project demonstrates an end-to-end approach to customer behavior analysis using Python, SQL and Power BI.

It gave me practical experience with data cleaning, exploratory analysis, SQL-based business analysis, dashboard development and converting analytical findings into actionable business recommendations.
