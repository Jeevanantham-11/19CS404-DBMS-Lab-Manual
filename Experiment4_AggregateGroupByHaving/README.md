# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
What is the average dosage prescribed for each medication?

```sql
select medication, avg(cast(Dosage as float)) as AvgDosage
FROM Prescriptions
group by Medication;
```

**Output:**

<img width="1325" height="551" alt="image" src="https://github.com/user-attachments/assets/7ab1c6c8-d04c-46a8-8f2f-a232410c9d32" />

**Question 2**
---
What is the total number of medications prescribed for each patient?

```sql
Select PatientID, Count(Medication) as TotalMedications
From Prescriptions
group by PatientID;
```

**Output:**

<img width="1317" height="548" alt="image" src="https://github.com/user-attachments/assets/a69efa39-0b61-425d-b8cb-06ff80e6980b" />


**Question 3**
---
What is the most common diagnosis among patients?

```sql
select Diagnosis, Count(*) as DiagnosisCount
From MedicalRecords
group by Diagnosis
order by DiagnosisCount Desc
Limit 1;
```

**Output:**

<img width="1317" height="256" alt="image" src="https://github.com/user-attachments/assets/de12523c-7ca5-49eb-aa38-6ea0c8f313db" />


**Question 4**
---
Write a SQL query to find the maximum purchase amount.

```sql
select Max(purch_amt) as MAXIMUM
From orders;
```

**Output:**

<img width="1317" height="257" alt="image" src="https://github.com/user-attachments/assets/58099186-7542-445b-a569-c780e07cb7e4" />


**Question 5**
---
Write a SQL query to find the shortest email address in the customer table?

```sql
select name, email, length(email) as min_email_length
from customer
order by length(email) asc
limit 1;
```

**Output:**

<img width="1322" height="265" alt="image" src="https://github.com/user-attachments/assets/d90ac3eb-1b2b-4f66-a871-4c360d2c699c" />


**Question 6**
---
Write a SQL query to find Who has the highest income among employee living in California?
```sql
select name, max(income)
from employee
where city = 'California';
```

**Output:**

<img width="1317" height="251" alt="image" src="https://github.com/user-attachments/assets/9cae3f9d-3f62-44fd-80fc-d867fdb361f1" />


**Question 7**
---
Write a SQL query to find the average length of names for people living in Chennai?

```sql
select avg(Length(name)) as avg_name_length
from customer
where city='Chennai';
```

**Output:**

<img width="1307" height="257" alt="image" src="https://github.com/user-attachments/assets/fb096781-8beb-4dbb-ba6e-63f65c13127a" />


**Question 8**
---
Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the average work hours for each date, and excludes dates where the average work hour is not less than 10.

```sql
select jdate, AVG(workhour)
from employee1
group by jdate
Having Avg(workhour)<10;
```

**Output:**

<img width="1321" height="267" alt="image" src="https://github.com/user-attachments/assets/0a01c283-1fee-4e91-9470-cbf0af6f4888" />


**Question 9**
---
Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the total salary sum for each group, and excludes groups where the total salary sum is not greater than 5000.

```sql
select (age/5)*5 as age_group, SUM(salary)
from customer1
group by (age/5)
having sum(salary)>5000;
```

**Output:**

<img width="1317" height="285" alt="image" src="https://github.com/user-attachments/assets/045b6c2c-dd06-4c18-b743-d7d613eb8341" />


**Question 10**
---
Write the SQL query to find how many patients have more than 3 medical records?.

```sql
select PatientID, Count(*) as TotalRecords
From MedicalRecords
Group by PatientID
having count(*)>3;
```

**Output:**

<img width="1315" height="271" alt="image" src="https://github.com/user-attachments/assets/345740bd-286a-470a-9056-856931d82933" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
