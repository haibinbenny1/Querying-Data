# MySQL Assignment 2 – Querying Data

## 1. Project Overview

This assignment focuses on retrieving, filtering, sorting, grouping and analyzing data using MySQL.

I continued working with the Employee Database created in Assignment 1 and used the provided employee dataset to perform different SQL queries.

## 2. Database Information

**Database Name:** Employee

**Tables Used:**
- Departments
- Location
- Employees

**Dataset:**
- 13 Departments
- 4 Locations
- 30 Employees

## 3. SQL Queries and Explanations

### Q1. DISTINCT – Retrieve Unique Salaries

**SQL Query:**

```sql
SELECT DISTINCT salary
FROM Employees;
```

**Explanation:**

The DISTINCT keyword retrieves unique salary values from the Employees table. It removes duplicate salaries from the result.

### Q2. ALIAS (AS) – Rename Column Names

**SQL Query:**

```sql
SELECT
    age AS Employee_Age,
    salary AS Employee_Salary
FROM Employees;
```

**Explanation:**

The AS keyword provides temporary names to columns in the query result.

Here, age is displayed as Employee_Age and salary is displayed as Employee_Salary. The original table column names remain unchanged.

### Q3. WHERE Clause and Operators

#### Q3.1 Retrieve Employees with Salary Greater Than ₹50,000 and Hired Before 2016

**SQL Query:**

```sql
SELECT *
FROM Employees
WHERE salary > 50000
AND hire_date < '2016-01-01';
```

**Explanation:**

The WHERE clause filters records based on specific conditions.

- salary > 50000 retrieves employees earning more than ₹50,000.
- hire_date < '2016-01-01' retrieves employees hired before January 1, 2016.
- AND ensures that both conditions must be satisfied.

#### Q3.2 Find and Update Missing Designations

**Find Missing Designation:**

```sql
SELECT employee_id, employee_name, designation
FROM Employees
WHERE designation IS NULL;
```

**Update Missing Designation:**

```sql
UPDATE Employees
SET designation = 'Data Scientist'
WHERE employee_id = 5004;
```

**Explanation:**

IS NULL identifies records where the designation is missing.

The UPDATE statement changes the missing designation to Data Scientist for the employee with ID 5004.

### Q4. ORDER BY – Sort Employee Records

**SQL Query:**

```sql
SELECT *
FROM Employees
ORDER BY department_id ASC, salary DESC;
```

**Explanation:**

ORDER BY sorts employee records.

- ASC sorts department IDs in ascending order.
- DESC sorts salaries in descending order.

Employees are sorted by department first, with higher salaries appearing first within each department.

### Q5. LIMIT – Display First 5 Employees Hired in 2018

**SQL Query:**

```sql
SELECT *
FROM Employees
WHERE YEAR(hire_date) = 2018
ORDER BY hire_date ASC
LIMIT 5;
```

**Explanation:**

The YEAR() function extracts the year from the hire_date column.

ORDER BY arranges employees by joining date, and LIMIT 5 displays only the first five records.

### Q6. Aggregate Functions

#### Q6.1 Calculate Total Salary in the Finance Department

**SQL Query:**

```sql
SELECT SUM(e.salary) AS Total_Finance_Salary
FROM Employees e
INNER JOIN Departments d
ON e.department_id = d.department_id
WHERE d.department_name = 'Finance';
```

**Explanation:**

The SUM() function calculates the total salary of employees.

INNER JOIN connects the Employees and Departments tables using department_id. The WHERE condition selects employees belonging to the Finance department.

#### Q6.2 Find Minimum Employee Age

**SQL Query:**

```sql
SELECT MIN(age) AS Minimum_Age
FROM Employees;
```

**Explanation:**

The MIN() function returns the smallest age value from the Employees table.

### Q7. GROUP BY

#### Q7.1 Find Maximum Salary for Each Location

**SQL Query:**

```sql
SELECT
    l.location,
    MAX(e.salary) AS Maximum_Salary
FROM Employees e
INNER JOIN Location l
ON e.location_id = l.location_id
GROUP BY l.location;
```

**Explanation:**

The MAX() function finds the highest salary.

INNER JOIN connects employees with their locations, while GROUP BY groups employees according to their location.

#### Q7.2 Calculate Average Salary for Designations Containing 'Analyst'

**SQL Query:**

```sql
SELECT
    designation,
    AVG(salary) AS Average_Salary
FROM Employees
WHERE designation LIKE '%Analyst%'
GROUP BY designation;
```

**Explanation:**

The LIKE operator searches for designations containing the word Analyst.

The AVG() function calculates the average salary, and GROUP BY displays the average separately for each designation.

### Q8. HAVING

#### Q8.1 Find Departments with Fewer Than 3 Employees

**SQL Query:**

```sql
SELECT
    d.department_name,
    COUNT(e.employee_id) AS Total_Employees
FROM Departments d
LEFT JOIN Employees e
ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
HAVING COUNT(e.employee_id) < 3;
```

**Explanation:**

COUNT() calculates the number of employees in each department.

LEFT JOIN includes all departments, even those without employees.

HAVING filters the grouped results and displays departments with fewer than three employees.

#### Q8.2 Find Locations with Female Employees Whose Average Age Is Below 30

**SQL Query:**

```sql
SELECT
    l.location,
    AVG(e.age) AS Average_Age
FROM Employees e
INNER JOIN Location l
ON e.location_id = l.location_id
WHERE e.gender = 'F'
GROUP BY l.location
HAVING AVG(e.age) < 30;
```

**Explanation:**

The WHERE condition selects female employees.

The AVG() function calculates their average age for each location.

GROUP BY groups employees by location, and HAVING displays only locations where the average age is below 30.

### Q9. INNER JOIN – Employee and Department Details

**SQL Query:**

```sql
SELECT
    e.employee_name,
    e.designation,
    d.department_name
FROM Employees e
INNER JOIN Departments d
ON e.department_id = d.department_id;
```

**Explanation:**

INNER JOIN combines matching records from the Employees and Departments tables.

The query displays employee names, designations and their corresponding department names.

### Q10. LEFT JOIN – Count Employees in Each Department

**SQL Query:**

```sql
SELECT
    d.department_name,
    COUNT(e.employee_id) AS Total_Employees
FROM Departments d
LEFT JOIN Employees e
ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

**Explanation:**

LEFT JOIN returns all departments, including departments without employees.

COUNT() calculates the number of employees in each department.

Departments without employees will show a count of zero.

### Q11. RIGHT JOIN – Display All Locations and Employees

**SQL Query:**

```sql
SELECT
    l.location,
    e.employee_name
FROM Employees e
RIGHT JOIN Location l
ON e.location_id = l.location_id;
```

**Explanation:**

RIGHT JOIN returns all records from the Location table, including locations without assigned employees.

If a location does not have an employee, the employee_name column displays NULL.

## 4. SQL Concepts Practiced

| Category | SQL Concepts |
|---|---|
| Data Retrieval | SELECT, DISTINCT |
| Aliases | AS |
| Filtering | WHERE, AND, LIKE, IS NULL |
| Data Modification | UPDATE |
| Sorting | ORDER BY, ASC, DESC |
| Limiting | LIMIT |
| Aggregate Functions | SUM, MIN, MAX, AVG, COUNT |
| Grouping | GROUP BY, HAVING |
| Joins | INNER JOIN, LEFT JOIN, RIGHT JOIN |

## 5. Conclusion

Successfully completed MySQL Assignment 2 – Querying Data.

This assignment helped me practice SQL queries for retrieving, filtering, sorting, grouping and analyzing employee data. I also worked with aggregate functions and different JOIN operations to retrieve related information from multiple tables.
