# Exploring SQL Fundamentals

**Database Learning Journey — Phase 03**

## Introduction

After spending time understanding how databases are structured, how tables organise information and how relationships are established between them, I wanted to understand how we actually interact with these databases.

This led me to SQL (Structured Query Language).

My exploration started with understanding how SQL communicates with relational databases and gradually moved into creating database structures, manipulating information, retrieving records and working with relationships between tables.

## Getting Started with SQL

One of the first things I discovered was that SQL is not just a language for retrieving information. It provides different commands for managing almost every aspect of a relational database.

For example, I learned that SELECT is used to retrieve information, INSERT adds new records, UPDATE modifies existing records and DELETE removes records.

I also discovered that SQL commands are grouped according to the kind of operations they perform. Commands such as CREATE, ALTER and DROP belong to Data Definition Language (DDL), which focuses on database structures.

## Creating and Modifying Database Structures

I explored how to create databases and introduce tables into them.

One thing that became clearer to me was the distinction between a database and a table. A database acts as the overall container for related information, while tables provide a way to organise that information.

I experimented with creating a hospital database and introducing a Patients table.

```sql
CREATE DATABASE HospitalDB;

USE HospitalDB;

CREATE TABLE Patients (
    Patient_ID INT,
    Name VARCHAR(100),
    Age INT
);
```

While doing this, I also became more familiar with data types. I understood that INT is used for whole numbers, while VARCHAR allows variable-length text up to a specified limit.

I then explored how existing structures can be modified. For example, if I wanted to introduce an email column into an existing Patients table, I could use ALTER instead of creating the table again.

```sql
ALTER TABLE Patients
ADD Email VARCHAR(150);
```

This helped me understand that database structures can evolve as an application develops.

## Learning How Information Enters and Leaves a Database

After understanding how tables are created, I moved on to manipulating the information stored inside them.

I discovered that INSERT, UPDATE and DELETE handle three different operations.

```sql
-- Adding a new patient
INSERT INTO Patients (Patient_ID, Name, Age)
VALUES (1, 'Victor', 20);

-- Modifying existing information
UPDATE Patients
SET Age = 21
WHERE Patient_ID = 1;

-- Removing a patient
DELETE FROM Patients
WHERE Patient_ID = 1;
```

One important thing I learned during this process was the importance of the WHERE clause.

Initially, I understood WHERE mainly as a way of locating the records where changes should be made. However, I later discovered that it also plays an important role in retrieving information.

I also learned why UPDATE and DELETE statements must be written carefully. Without an appropriate condition, an operation can affect every record in the table.

## Exploring Data Retrieval, Filtering and Sorting

I wanted to understand how applications retrieve only the information they need instead of requesting everything stored in a database.

This introduced me to SELECT and WHERE.

```sql
SELECT Name, Age
FROM Patients
WHERE Age >= 18;
```

Through this example, I understood that SELECT determines which columns I want to retrieve, while WHERE determines which records meet the condition.

I also explored different filtering operators, including AND, OR, IN, BETWEEN, LIKE and IS NULL.

These operators make it possible to construct more specific queries. For example, BETWEEN can be used to retrieve records within a particular range, while LIKE allows searches based on text patterns.

Another discovery was ORDER BY, which allows retrieved information to be arranged in a particular order.

```sql
SELECT *
FROM Patients
ORDER BY Age DESC;
```

I learned that ASC arranges information from lowest to highest, while DESC arranges it from highest to lowest.

## Moving Beyond Individual Records

As I continued exploring SQL, I discovered that it could do much more than retrieve individual records.

I learned about aggregate functions, which allow calculations to be performed across multiple records.

Some of the functions I explored included COUNT(), SUM(), AVG(), MIN() and MAX().

For example:

```sql
SELECT AVG(Age)
FROM Patients;
```

This calculates the average age of the patients stored in the table.

I then moved on to GROUP BY and HAVING. What I found interesting was that SQL could organise records into groups and perform calculations on each group.

```sql
SELECT Age, COUNT(*) AS TotalPatients
FROM Patients
GROUP BY Age
HAVING COUNT(*) > 2;
```

This query groups patients according to their age and only returns groups containing more than two patients.

I also clarified the difference between WHERE and HAVING. WHERE filters individual records before grouping, while HAVING filters the resulting groups.

## Understanding How SQL Works With Related Tables

Since I had already explored primary keys, foreign keys and relationships in the previous phase, I wanted to understand how SQL uses those relationships when retrieving information.

This led me to JOINs.

I discovered that information in a relational database is often distributed across multiple tables, and JOINs make it possible to bring related information together.

For example, a Patients table can contain patient details, while an Appointments table contains appointment information. Both can be connected using Patient_ID.

```sql
SELECT Patients.Name, Appointments.Appointment_ID
FROM Patients
INNER JOIN Appointments
ON Patients.Patient_ID = Appointments.Patient_ID;
```

I explored INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL OUTER JOIN.

What helped me understand them was recognising which table's records are preserved when a matching record cannot be found.

I also discovered that not every database system implements every JOIN in exactly the same way. For example, MySQL does not directly support FULL OUTER JOIN.

## Discovering Subqueries

Another concept I explored was the subquery.

Before this, I was used to writing SQL statements as individual queries. I discovered that a query can actually be placed inside another query to help produce the final result.

```sql
SELECT Name
FROM Patients
WHERE Patient_ID IN (
    SELECT Patient_ID
    FROM Appointments
);
```

In this example, the inner query retrieves patient IDs from the Appointments table. The outer query then uses those IDs to retrieve the corresponding patient names.

This helped me understand how SQL queries can work together to solve more complex retrieval problems.

## Exploring Database Constraints

I also wanted to understand how databases prevent incorrect information from being stored.

This introduced me to constraints.

I learned that constraints are rules applied to columns to maintain data integrity. For example, a PRIMARY KEY ensures that records can be uniquely identified, while a FOREIGN KEY helps establish relationships between tables.

I also explored NOT NULL, UNIQUE, CHECK and DEFAULT.

What stood out to me was that a database does not simply store whatever information an application sends to it. It can also enforce rules that determine whether the information is acceptable.

For example:

```sql
CREATE TABLE Patients (
    Patient_ID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(150) UNIQUE,
    Age INT CHECK (Age >= 0)
);
```

This made me appreciate the importance of enforcing data rules at the database level rather than depending entirely on application code.

## Views and Stored Procedures

This was one of the areas that initially took me longer to understand.

I first explored views and thought they were similar to caches. However, I eventually understood that a normal view does not store a separate copy of the query results. Instead, it stores a query definition that behaves like a virtual table.

For example, if I frequently needed to retrieve adult patients, I could create a view.

```sql
CREATE VIEW AdultPatients AS
SELECT *
FROM Patients
WHERE Age >= 18;
```

I could then retrieve the information by querying the view itself.

```sql
SELECT *
FROM AdultPatients;
```

I discovered that views are useful when I want to simplify complicated queries or provide a reusable way of accessing selected information.

Stored procedures were a little different.

I eventually understood them as sets of SQL instructions saved inside the database and executed whenever needed.

For example, instead of repeatedly writing the same database operation, I could save it as a procedure.

```sql
-- MySQL example
DELIMITER //

CREATE PROCEDURE GetAllPatients()
BEGIN
    SELECT * FROM Patients;
END //

DELIMITER ;

CALL GetAllPatients();
```

The distinction that finally made sense to me was that a view provides a reusable way to access selected data, while a stored procedure provides a reusable way to execute database operations.

## Final Thoughts

This phase helped me move from understanding how relational databases are structured to understanding how they are actually used.

I now have a clearer picture of how information is created, retrieved, modified and managed through SQL.

One of my biggest discoveries was that SQL is not simply about writing SELECT statements. It involves understanding how information is organised, how different tables communicate, how database rules are enforced and how operations can be made reusable.

With this foundation, I am moving into the next phase, where I will explore database normalisation and how database structures can be improved to reduce unnecessary duplication and maintain consistency.
