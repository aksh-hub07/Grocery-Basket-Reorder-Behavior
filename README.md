# Grocery Basket & Reorder Behavior

## Live Interactive Dashboard

[Launch BasketIQ Dashboard](https://aksh-hub07.github.io/Grocery-Basket-Reorder-Behavior/)

![Dashboard Preview](screenshots/overview.png)

## Final Project Report

[View Final Project Report (PDF)](Grocery_Final_Report.pdf)

## Project Overview

A Database Management System (DBMS) project using Python and MySQL to analyse grocery purchasing patterns, customer behaviour, product reorder rates and sales trends.

## Objectives

- Design a relational grocery database.
- Analyse customer purchasing behaviour.
- Identify frequently purchased products.
- Calculate product reorder rates.
- Perform market basket analysis.
- Visualize business insights.

## Technology Stack

- Python
- MySQL
- Pandas
- Matplotlib
- Jupyter Notebook
- ReportLab
- VS Code

## Dataset

The project uses a synthetically generated grocery dataset.

| Table | Records |
|---|---:|
| Customers | 100 |
| Categories | 5 |
| Products | 25 |
| Orders | 500 |
| Order Items | 2459 |

## DBMS Concepts Implemented

- Primary and Foreign Keys
- Database Normalization
- Constraints
- Joins and Self Joins
- Aggregate Functions
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Views and Indexes

## Key Findings

| Metric | Result |
|---|---|
| Total Revenue | INR 326,880 |
| Average Order Value | INR 653.76 |
| Average Basket Size | 4.92 products |
| Customer Repeat Purchase Rate | 96.97% |
| Most Purchased Product | Capsicum |
| Highest Revenue Category | Staples |
| Highest Reorder Rate | Onion (52.76%) |
| Most Frequent Product Pair | Butter and Capsicum |
| Highest Revenue City | Noida |

These results describe synthetic data, not actual retail transactions.

## Entity Relationship Diagram

![ER Diagram](graphs/er_diagram.png)

## Data Visualizations

### Top Purchased Products

![Top Products](graphs/top_products.png)

### Product Reorder Rate

![Reorder Rate](graphs/reorder_rate.png)

### Monthly Sales Trend

![Monthly Sales](graphs/monthly_sales.png)

### Category Revenue

![Category Revenue](graphs/category_revenue.png)

## How to Run

1. Clone or download this repository.
2. Install Python and MySQL.
3. Start the MySQL server.
4. Install the required Python libraries:

       pip install mysql-connector-python pandas matplotlib reportlab notebook

5. Open Grocery_Basket_Analysis.ipynb.
6. Select the Python kernel.
7. Enter your MySQL password when prompted.
8. Execute the notebook sequentially.

**Warning:** The database reset cell deletes and recreates the project tables in grocery_db. Use a dedicated project database.

## Project Files

- Grocery_Basket_Analysis.ipynb - Complete implementation
- Grocery_Project_Report_akshat.pdf - Final project report
- graphs/ - ER diagram and visualizations

## Conclusion

This project demonstrates how relational databases, SQL analytics and Python visualization can be combined to analyse grocery purchasing and reorder behaviour.

## Author

**Akshat Goel**

B.Tech CSE | GLA University

Academic Year: 2026-27
