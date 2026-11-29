# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
Create a table named Attendance with the following constraints:

- AttendanceID as INTEGER should be the primary key.
- EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
- AttendanceDate as DATE.
- Status as TEXT should be one of 'Present', 'Absent', 'Leave'.

```sql
create table Attendance(
AttendanceID Integer primary Key,
EmployeeID Integer,
AttendanceDate Date,
Status Text check (Status IN('Present','Absent','Leave')),
Foreign Key (EmployeeID) references Employees(EmployeeID)
);
```

**Output:**

<img width="1290" height="732" alt="image" src="https://github.com/user-attachments/assets/5812b1f2-1374-4306-b0c6-b60a988e88e2" />


**Question 2**
---
Create a table named Products with the following constraints:
- ProductID as INTEGER should be the primary key.
- ProductName as TEXT should be unique and not NULL.
- Price as REAL should be greater than 0.
- StockQuantity as INTEGER should be non-negative.

```sql
create table Products(
ProductID Integer primary key,
ProductName Text Unique Not Null,
Price Real check (Price>0),
StockQuantity Integer check (StockQuantity>0)
);
```

**Output:**

<img width="1280" height="700" alt="image" src="https://github.com/user-attachments/assets/61dd0f5a-a945-47e0-9624-0df02b463ff1" />


**Question 3**
---
Create a table named Shipments with the following constraints:
- ShipmentID as INTEGER should be the primary key.
- ShipmentDate as DATE.
- SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID).
- OrderID as INTEGER should be a foreign key referencing Orders(OrderID).

```sql
Create table Shipments(
ShipmentID INTEGER Primary Key,
ShipmentDate Date,
SupplierID Integer,
OrderID INTEGER,
Foreign Key (SupplierID) references Suppliers(SupplierID), 
Foreign Key (OrderID) references Orders(OrderID)
);
```

**Output:**

<img width="1290" height="665" alt="image" src="https://github.com/user-attachments/assets/ee585e12-9ec8-49c6-a6da-5820a4af355a" />


**Question 4**
---
Write a SQL query to add a new column MobileNumber of type NUMBER and a new column Address of type VARCHAR(100) to the Student_details table.

```sql
Alter table Student_details add column MobileNumber NUMBER;
Alter table Student_details add column Address VARCHAR(100);
```

**Output:**

<img width="1285" height="785" alt="image" src="https://github.com/user-attachments/assets/e5333a34-7971-4245-b633-86d875c91543" />


**Question 5**
---
Create a table named Customers with the following columns:

- CustomerID as INTEGER
- Name as TEXT
- Email as TEXT
- JoinDate as DATETIME

```sql
create table Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME
);
```

**Output:**

<img width="1280" height="787" alt="image" src="https://github.com/user-attachments/assets/3cf743f4-3a61-431e-94fe-d159633afa67" />


**Question 6**
---
Write an SQL query to add a new column salary of type INTEGER to the Employees table, with a CHECK constraint that ensures the value in this column is greater than 0.

```sql
Alter table Employees
add column salary INTEGER check (salary>0);
```

**Output:**

<img width="1281" height="687" alt="image" src="https://github.com/user-attachments/assets/44de70f0-668f-4611-88dd-3c9a17bbb540" />


**Question 7**
---
Insert a record with EmployeeID 001, Name Sarah Parker, Position Manager, Department HR, and Salary 60000 into the Employee table.

```sql
Insert Into Employee(EmployeeID,Name,Position,Department,Salary)
Values('1','Sarah Parker','Manager',"HR",60000);
```

**Output:**

<img width="1291" height="652" alt="image" src="https://github.com/user-attachments/assets/cd30d4bf-68ca-4d72-871a-79d436c68e58" />


**Question 8**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```sql
Insert Into Books(ISBN,Title,Author,Publisher,YearPublished)
Select ISBN,Title,AUthor,Publisher,YearPublished
From Out_of_print_books;
```

**Output:**

<img width="1287" height="712" alt="image" src="https://github.com/user-attachments/assets/72f48d4d-40c9-4654-ae40-ce031e49ac70" />


**Question 9**
---
In the Student_details table, insert a student record where some fields are NULL, another record where all fields are filled without any NULL values, and a third record where some fields are filled, and others are left as NULL.

```sql
Insert into Student_details('RollNo','Name','Gender','Subject','Marks')
Values(205,'Olivia Green','F',Not null,Not null);
Insert into Student_details('RollNo','Name','Gender','Subject','Marks') 
Values(207,'Liam Smith','M','Mathematic',85);
Insert into Student_details('RollNo','Name','Gender','Subject','Marks') 
values(208,'Sophia Johns','F','Science',not null);
```

**Output:**
<img width="1285" height="687" alt="image" src="https://github.com/user-attachments/assets/c6c65dd7-de22-4e8d-9831-2addf4299d65" />


**Question 10**
---
Create a table named ProjectAssignments with the following constraints:
- AssignmentID as INTEGER should be the primary key.
- EmployeeID as INTEGER should be a foreign key referencing Employees(EmployeeID).
- ProjectID as INTEGER should be a foreign key referencing Projects(ProjectID).
- AssignmentDate as DATE should be NOT NULL.

```sql
create table ProjectAssignments(
AssignmentID INTEGER primary key,
EmployeeID Integer,
ProjectID Integer,
AssignmentDate Date Not null,
foreign key (EmployeeID) references Employees(EmployeeID), 
Foreign Key (ProjectID) references Projects(ProjectID)
);
```

**Output:**

<img width="1282" height="697" alt="image" src="https://github.com/user-attachments/assets/dcc6837b-89fd-4e6f-ac43-28d978d475c3" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
