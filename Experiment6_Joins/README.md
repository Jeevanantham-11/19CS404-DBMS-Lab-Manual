# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="922" height="532" alt="image" src="https://github.com/user-attachments/assets/ec3ac9bf-408a-4c08-9157-7d621040946e" />


```sql
SELECT 
    s.name AS "Salesman",
    c.cust_name,
    c.city
FROM salesman s
JOIN customer c
    ON s.city = c.city;

```

**Output:**

<img width="1288" height="690" alt="image" src="https://github.com/user-attachments/assets/2fb3d30f-ac40-453b-9584-ed980ead6e38" />


**Question 2**
---
<img width="1258" height="142" alt="image" src="https://github.com/user-attachments/assets/80cb173a-8b66-4706-b275-39ad113c39f8" />


```sql
SELECT 
    c.cust_name,
    o.ord_no,
    o.ord_date,
    o.purch_amt
FROM customer c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id;

```

**Output:**

<img width="1285" height="777" alt="image" src="https://github.com/user-attachments/assets/24b57064-61e5-4c39-a11b-879ef1485fc4" />


**Question 3**
---
<img width="1252" height="513" alt="image" src="https://github.com/user-attachments/assets/a90440d0-5d97-459c-a756-752a875b2e1e" />


```sql
SELECT patients.*
FROM patients
INNER JOIN doctors
ON patients.doctor_id = doctors.doctor_id
WHERE doctors.first_name = 'John'
AND doctors.last_name = 'Smith';
```

**Output:**

<img width="1286" height="441" alt="image" src="https://github.com/user-attachments/assets/4327b09f-c18b-4a12-b4e4-71ad3102af0d" />


**Question 4**
---
<img width="1277" height="666" alt="image" src="https://github.com/user-attachments/assets/13f282d8-eebb-4194-8f07-1d939b71d021" />


```sql
SELECT orders.ord_no,
       orders.purch_amt,
       customer.cust_name,
       customer.city
FROM orders
INNER JOIN customer
ON orders.customer_id = customer.customer_id
WHERE orders.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1285" height="487" alt="image" src="https://github.com/user-attachments/assets/f6f0a4ca-da0c-44e4-a710-dee298b1baed" />



**Question 5**
---
<img width="1248" height="442" alt="image" src="https://github.com/user-attachments/assets/c57d2b05-f68d-437f-8f29-bf5d06b4535c" />


```sql
SELECT p.*
FROM patients p
INNER JOIN appointments a
ON p.patient_id = a.patient_id
WHERE a.appointment_date BETWEEN '2024-02-01' AND '2024-02-28';
```

**Output:**

<img width="1288" height="435" alt="image" src="https://github.com/user-attachments/assets/d8cfc88c-1366-40da-9ded-af51d477c3f9" />


**Question 6**
---
<img width="1276" height="517" alt="image" src="https://github.com/user-attachments/assets/f64e120b-886d-4197-ac5f-2289ce091946" />


```sql
SELECT patients.*,
       doctors.specialization AS doctor_specialization
FROM patients
INNER JOIN doctors
ON patients.doctor_id = doctors.doctor_id;
```

**Output:**

<img width="1287" height="568" alt="image" src="https://github.com/user-attachments/assets/92543be5-4c60-407e-b0a1-a686f4cdd1d0" />


**Question 7**
---
<img width="1278" height="127" alt="image" src="https://github.com/user-attachments/assets/c3673c29-515f-462a-afa4-84e2e9fb0c3f" />


```sql
SELECT c.cust_name,
       s.commission
FROM customer c
LEFT JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="757" height="855" alt="image" src="https://github.com/user-attachments/assets/1e69ae2f-e4c0-4846-ad9e-930b9f23b994" />


**Question 8**
---
<img width="1186" height="523" alt="image" src="https://github.com/user-attachments/assets/9be895d3-134c-473a-ac27-a29e71f13cd9" />


```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS Salesman,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1123" height="782" alt="image" src="https://github.com/user-attachments/assets/7e111dfe-f7cf-40cd-bad2-23d1ce09b381" />


**Question 9**
---
<img width="1277" height="593" alt="image" src="https://github.com/user-attachments/assets/419af1e6-d356-4477-b447-b583ad4baedc" />


```sql
SELECT c.cust_name,
       c.city,
       o.ord_no,
       o.ord_date,
       o.purch_amt AS "Order Amount"
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1312" height="696" alt="image" src="https://github.com/user-attachments/assets/ef030b31-691a-4059-839e-6986ae0f8943" />


**Question 10**
---
<img width="1067" height="780" alt="image" src="https://github.com/user-attachments/assets/68b01ad6-f8eb-48df-aee9-d417eac5c93a" />


```sql
SELECT o.ord_no,
       o.ord_date,
       o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS Salesman,
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1307" height="707" alt="image" src="https://github.com/user-attachments/assets/6fd51c6a-67e4-4865-babd-18dc240a070c" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
