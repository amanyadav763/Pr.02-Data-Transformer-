# Pr.02-Data-Transformer-


PR. 2 – Data Transformer (MySQL 8.0+)

Project Overview

Data Transformer is a practical SQL project developed using MySQL 8.0+. It focuses on transforming, analyzing, and retrieving data from relational databases using SQL queries.

The project demonstrates different SQL concepts, including joins, subqueries, date functions, string functions, window functions, and conditional statements.

Objectives

- Understand relational database management.
- Create and manage tables using MySQL.
- Perform different types of SQL joins.
- Use subqueries to retrieve analytical results.
- Apply date and string functions for data transformation.
- Calculate running totals and rank records using window functions.
- Categorize data using CASE statements.

Database Structure

Database Name: "data_transformer"

The project contains three tables:

1. Customers

Stores customer information.

- CustomerID (Primary Key)
- FirstName
- LastName
- Email
- RegistrationDate

2. Orders

Stores customer order details.

- OrderID (Primary Key)
- CustomerID (Foreign Key)
- OrderDate
- TotalAmount

3. Employees

Stores employee information.

- EmployeeID (Primary Key)
- FirstName
- LastName
- Department
- HireDate
- Salary

SQL Concepts Covered

1. Joins

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN simulation using UNION ALL

2. Subqueries

- Customers with orders above the average order amount.
- Employees earning above the average salary.

3. Date Functions

- YEAR()
- MONTH()
- DATEDIFF()
- CURDATE()
- DATE_FORMAT()

4. String Functions

- CONCAT()
- REPLACE()
- UPPER()
- LOWER()
- TRIM()

5. Window Functions

- SUM() OVER() – Running Total
- RANK() OVER() – Ranking Orders

6. Conditional Statements

- CASE WHEN
- Discount calculation based on order amount.
- Employee salary categorization into High, Medium, and Low.

Sample Data

The project includes sample records for:

- Customers
- Orders
- Employees

Additional test records are included to demonstrate different join results, NULL values, discount conditions, and salary categories.

Tools & Technologies

- MySQL 8.0+
- MySQL Workbench
- SQL

How to Run the Project

1. Install MySQL 8.0 or later.
2. Open MySQL Workbench.
3. Create a new SQL query tab.
4. Copy the project SQL script.
5. Execute the complete script.
6. Run individual SELECT queries to view the results.

Expected Learning Outcomes

After completing this project, you will understand how to:

- Retrieve data from multiple tables.
- Analyze customer orders and employee salaries.
- Transform dates and string values.
- Calculate running totals and rankings.
- Apply business rules using conditional logic.
- Perform data analysis using SQL.

Conclusion

Data Transformer is designed to strengthen practical SQL skills and develop a better understanding of database management and data analysis.

This project provides hands-on experience with essential MySQL techniques that are useful for MIS Executive, Data Analyst, and SQL-related roles.

---

Project: PR. 2 – Data Transformer
Database: MySQL 8.0+
Author: Aman Yadav