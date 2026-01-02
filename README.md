# Online Bookstore Sales Analysis (SQL + Power BI)

## Project Overview
This project analyzes a structured sample dataset representing an online bookstore using PostgreSQL for SQL analysis and Power BI for data visualization.
The objective is to answer common business questions related to sales performance, customer behavior, and inventory management using SQL, and then visualize the insights through an interactive dashboard.

---

## Tools & Technologies
- PostgreSQL (SQL)
- Power BI
- CSV datasets

---

## Database Schema
The database consists of three tables:

- **Books**: Book details including title, genre, price, and stock
- **Customers**: Customer profile information
- **Orders**: Transaction-level order and sales data

(Relationships: Customers → Orders ← Books)

---

## SQL Analysis
The following business questions were answered using SQL queries:

- Total revenue generated
- Total books sold
- Revenue by individual book
- Customers with repeat purchases
- Top customer by total spending
- Low-stock books
- Orders within a specific date range

### SQL Concepts Used
- JOINs
- GROUP BY
- HAVING
- Aggregate functions
- Date-based filtering

---

## Power BI Dashboard
An interactive Power BI dashboard was created to visualize:

- Sales trends over time
- Top-selling books by revenue
- Customer spending and repeat customers
- Low-stock alerts
- Current inventory distribution by genre

---

## Dashboard Preview
![Dashboard](Online-Bookstore-Sales-Analysis/Screenshots/dashboard.png)

---

## Key Insights
- A small number of books contribute a large portion of total revenue
- Repeat customers generate significant sales value
- Certain genres show consistently low inventory levels, indicating frequent restocking needs
- Sales patterns vary clearly over time

---

## Project Scope
This is a portfolio project created for learning and practice purposes using a sample dataset that simulates real-world bookstore operations.









