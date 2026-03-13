# Retail Sales Analysis SQL Project

## Project Overview

**Project Title:** Retail Sales Analysis  
**Level:** Beginner  
**Database:** Project1

This project demonstrates SQL skills and techniques used by data analysts to explore, clean, and analyze retail sales data. The project involves creating a database, cleaning the dataset, performing exploratory data analysis (EDA), and solving business questions using SQL queries.
This project is designed for beginners who want to build a strong foundation in SQL and understand how data is analyzed in real-world retail businesses.

## Objectives

1. **Set up a retail sales database:** Create and manage a database to store retail transaction data.
2. **Data Cleaning:** Identify and remove records with missing or null values.
3. **Exploratory Data Analysis (EDA):** Understand the structure of the dataset.
4. **Business Analysis:** Use SQL queries to generate insights from sales data.

## Project Structure

### 1.Database Setup

- **Database Creation**: The project starts by creating a database named `Project1`.
- **Table Creation**: A table named `retail_sales` is created to store the sales data. The table structure includes columns for transaction ID, sale date, sale time, customer ID, gender, age, product category, quantity sold, price per unit, cost of goods sold (COGS), and total sale amount..

```sql
CREATE DATABASE Project1;
USE Project1;

CREATE TABLE retail_sales
(
transaction_id INT PRIMARY KEY,
sale_date DATE,
sale_time TIME,
customer_id INT,
gender VARCHAR(15),
age INT,
category VARCHAR(15),
quantity INT,
price_per_unit FLOAT,
cogs FLOAT,
total_sale FLOAT
);
```

### 2. Data Exploration & Cleaning

- **Record Count**: Determine the total number of records in the dataset.
- **Customer Count**: Find out how many unique customers are in the dataset.
- **Category Count**: Identify all unique product categories in the dataset.
- **Null Value Check**: Check for any null values in the dataset and delete records with missing data.

```sql
SELECT * FROM retail_sales;
SELECT COUNT(*) FROM retail_sales;
SELECT DISTINCT category FROM retail_sales;

SELECT * FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;

DELETE FROM retail_sales
WHERE 
    sale_date IS NULL OR sale_time IS NULL OR customer_id IS NULL OR 
    gender IS NULL OR age IS NULL OR category IS NULL OR 
    quantity IS NULL OR price_per_unit IS NULL OR cogs IS NULL;
```

Disable safe update mode to allow deletion of records during cleaning:
```sql
SET SQL_SAFE_UPDATES = 0;
```

### 3. Data Analysis & Findings
   
The following SQL queries were developed to answer specific business questions:

1. **Write a SQL query to retrieve all columns for sales made on '2022-11-05**:
```sql
SELECT * 
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

2. **Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold is more than 4 in the month of Nov-2022**:
```sql
SELECT * 
FROM retail_sales
WHERE category = 'Clothing'
AND quantity >= 4
AND MONTH(sale_date) = 11
AND YEAR(sale_date) = 2022;
```

3. **Write a SQL query to calculate the total sales (total_sale) for each category.**:
```sql
SELECT category, SUM(total_sale) AS Total_sales
FROM retail_sales 
GROUP BY category;
```

4. **Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category.**:
```sql
SELECT ROUND(AVG(age),2) Avg_age
FROM retail_sales
WHERE category = 'Beauty';
```

5. **Write a SQL query to find all transactions where the total_sale is greater than 1000.**:
```sql
SELECT *
FROM retail_sales
WHERE total_sale >= 1000;
```

6. **Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category.**:
```sql
SELECT category, gender, COUNT(transaction_id) AS transactions
FROM retail_sales
GROUP BY category, gender
ORDER BY category;
```

7. **Write a SQL query to calculate the average sale for each month. Find out best selling month in each year**:
```sql
SELECT year, month, avg_sale
FROM (
SELECT 
YEAR(sale_date) AS year,
MONTH(sale_date) AS month,
AVG(total_sale) AS avg_sale,
RANK() OVER (PARTITION BY YEAR(sale_date) ORDER BY AVG(total_sale) DESC) AS rnk
FROM retail_sales
GROUP BY YEAR(sale_date), MONTH(sale_date)
) AS t
WHERE rnk = 1;
```

8. **Write a SQL query to find the top 5 customers based on the highest total sales**:
```sql
SELECT customer_id, SUM(total_sale) AS Total_sales
FROM retail_sales
GROUP BY customer_id
ORDER BY Total_sales DESC
LIMIT 5;
```

9. **Write a SQL query to find the number of unique customers who purchased items from each category.**:
```sql
SELECT COUNT(DISTINCT customer_id) AS Unquie_customers, category
FROM retail_sales
GROUP BY category;
```

10. **Write a SQL query to create each shift and number of orders (Example Morning <12, Afternoon Between 12 & 17, Evening >17)**:
```sql
SELECT 
CASE 
WHEN HOUR(sale_time) <= 12 THEN 'Morning'
WHEN HOUR(sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
ELSE 'Evening'
END AS shift,
COUNT(*) AS number_of_orders
FROM retail_sales
GROUP BY shift;
```

11. **Find the total revenue generated each year**:
```sql
SELECT YEAR(sale_date) AS year, SUM(total_sale) AS total_revenue
FROM retail_sales
GROUP BY YEAR(sale_date)
ORDER BY year;
```

12. **Find the top 3 categories based on total sales**:
```sql
SELECT category, SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY category
ORDER BY total_sales DESC
LIMIT 3;
```

13. **Find the total number of orders placed each day**:
```sql
SELECT sale_date, COUNT(transaction_id) AS total_orders
FROM retail_sales
GROUP BY sale_date
ORDER BY sale_date;
```

14. **Find the busiest sales hour**:
```sql
SELECT HOUR(sale_time) AS hour, COUNT(*) AS total_orders
FROM retail_sales
GROUP BY hour
ORDER BY total_orders DESC;
```

15. **Calculate the profit generated by each category**:
```sql
SELECT category, SUM(total_sale - cogs) AS profit
FROM retail_sales
GROUP BY category
ORDER BY profit DESC;
```

16. **Find the total quantity of products sold in each category**:
```sql
SELECT category, SUM(quantity) AS total_quantity
FROM retail_sales
GROUP BY category
ORDER BY total_quantity DESC;
```

17. **Calculate the average sales amount for each category**:
```sql
SELECT category, AVG(total_sale) AS avg_sales
FROM retail_sales
GROUP BY category;
```

18. **Find the youngest and oldest customer**:
```sql
SELECT MIN(age) AS youngest_customer,
MAX(age) AS oldest_customer
FROM retail_sales;
```

## Findings

- **Customer Demographics**: The dataset includes customers from various age groups, with sales distributed across different categories such as Clothing and Beauty.
- **High-Value Transactions**: Several transactions had a total sale amount greater than 1000, indicating premium purchases.
- **Sales Trends**: Monthly analysis shows variations in sales, helping identify peak seasons.
- **Customer Insights**: The analysis identifies the top-spending customers and the most popular product categories.

## Reports

- **Sales Summary**: A detailed report summarizing total sales, customer demographics, and category performance.
- **Trend Analysis**: Insights into sales trends across different months and shifts.
- **Customer Insights**: Reports on top customers and unique customer counts per category.

## Conclusion

This project demonstrates how SQL can be used for data cleaning, exploration, and business analysis. By analyzing retail sales data, meaningful insights about customer behavior, product demand, and revenue trends can be generated.
This project provides a strong foundation for beginners preparing for data analyst roles.

## Author

**Mayuri Pitale**

SQL Data Analysis Project
