# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is LESS than $2500.

```sql
select ID, Name, AGE, ADDRESS, SALARY
from customers
where salary < 2500;
```

**Output:**

<img width="1352" height="736" alt="image" src="https://github.com/user-attachments/assets/fadfe840-6ba2-4a91-9e9d-9ee691893d9e" />


**Question 2**
---
From the following tables write a SQL query to count the number of customers with grades above the average in New York City. Return grade and count.

```sql
SELECT grade, COUNT(*)
FROM customer
GROUP BY grade
HAVING grade > (
    SELECT AVG(grade)
    FROM customer
    WHERE city = 'New York'
);

```

**Output:**
<img width="1333" height="656" alt="image" src="https://github.com/user-attachments/assets/5d8bebd6-e6b4-4e7a-b966-07fa316e1d66" />


**Question 3**
---
From the following tables write a SQL query to find the order values greater than the average order value of 10th October 2012. Return ord_no, purch_amt, ord_date, customer_id, salesman_id.

```sql
SELECT 
    ord_no, 
    purch_amt, 
    ord_date, 
    customer_id, 
    salesman_id
FROM 
    ORDERS
WHERE 
    purch_amt > (
        SELECT AVG(purch_amt) 
        FROM ORDERS 
        WHERE ord_date = '2012-10-10'
    );

```

**Output:**
<img width="1346" height="736" alt="image" src="https://github.com/user-attachments/assets/c3e12d26-2c3f-487d-91e1-d392fa7927c7" />


**Question 4**
---
From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.

```sql
SELECT 
    s.salesman_id, 
    s.name
FROM 
    salesman s
JOIN 
    customer c ON s.salesman_id = c.salesman_id
GROUP BY 
    s.salesman_id, 
    s.name
HAVING 
    COUNT(c.customer_id) > 1;
```

**Output:**

<img width="1350" height="747" alt="image" src="https://github.com/user-attachments/assets/04a0a204-2a4d-4cb6-b1db-1937699d0536" />


**Question 5**
---
Write a SQL query to Retrieve the medications with dosages equal to the lowest dosage

```sql
SELECT medication_id, medication_name, dosage
FROM Medications
WHERE dosage = (SELECT MIN(dosage) FROM Medications);
```

**Output:**
<img width="1346" height="691" alt="image" src="https://github.com/user-attachments/assets/a9d001bb-b3b2-4c1f-a510-6e29bed9aaff" />


**Question 6**
---
Write a SQL query to Retrieve the names and cities of customers who have the same city as customers with IDs 3 and 7

```sql
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**

<img width="1345" height="733" alt="image" src="https://github.com/user-attachments/assets/bc01e3ff-2132-4947-9154-86088c4b24e8" />


**Question 7**
---
Write a SQL query to List departments with names longer than the average length


```sql
SELECT 
    department_id, 
    department_name
FROM 
    Departments
WHERE 
    LENGTH(department_name) > (
        SELECT AVG(LENGTH(department_name)) 
        FROM Departments
    );
```

**Output:**

<img width="1343" height="692" alt="image" src="https://github.com/user-attachments/assets/9fc83e4b-2b6d-46a6-a734-6e25ec7d34bc" />


**Question 8**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose AGE is LESS than $30

```sql
SELECT * 
FROM CUSTOMERS 
WHERE AGE < 30;

```

**Output:**

<img width="1346" height="822" alt="image" src="https://github.com/user-attachments/assets/d4588ddc-288f-4b34-a89a-7467ba50e901" />


**Question 9**
---
Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    WHERE phone IS NOT NULL
    GROUP BY phone
    HAVING COUNT(*) = 1
);

```

**Output:**

<img width="1343" height="732" alt="image" src="https://github.com/user-attachments/assets/994f009a-38c4-4dde-a2ca-851197ccaec3" />


**Question 10**
---
Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi

```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi';

```

**Output:**

<img width="1338" height="652" alt="image" src="https://github.com/user-attachments/assets/eb4e8d79-2f0e-4b80-9a5a-31b285e12dc9" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
