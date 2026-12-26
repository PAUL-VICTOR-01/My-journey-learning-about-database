# Phase 1: Database Fundamentals

This phase was about understanding what databases are, why applications need them, and the different types of databases available.

I wanted to understand the foundation before moving into database design, SQL and database internals.

## 1. What Is a Database?

A database is an organised collection of data that can be stored, retrieved, managed and modified.

I initially thought of a database as just a place where information is stored. I later understood that organisation is important because it makes it easier to find, update and manage information.

## 2. What Is a DBMS?

A Database Management System (DBMS) is software that allows applications and users to create, manage and interact with databases.

Examples include:
- MySQL
- PostgreSQL
- Microsoft SQL Server
- Oracle Database

I initially misunderstood the relationship between MySQL and a database. I learned that MySQL is not simply the data container itself; it is a DBMS that helps manage the database.

## 3. Why Do Applications Need Databases?

Applications need databases to store information permanently and retrieve it when needed.

For example, a hospital application may need to store:
- Patient information
- Medical records
- Appointments
- Doctor information

Without a database, information could be lost when an application closes or restarts, depending on how the application is designed.

Databases also make it easier to search, update and manage large amounts of information.

## 4. Relational and Non-Relational Databases

### Relational databases

Relational databases organise information into tables containing rows and columns.

They use keys and relationships to connect related information.

Examples:
- MySQL
- PostgreSQL

### Non-relational databases

Non-relational databases use different ways of organising information rather than relying entirely on traditional relational tables.

For example, MongoDB stores information in document-like structures.

I learned that NoSQL does not mean there is no structure. It means the database does not follow the traditional relational model.

## 5. SQL and NoSQL

SQL is a language used to communicate with relational databases. It allows users to retrieve, insert, update and delete data.

NoSQL is a broad category of non-relational database systems. It is not a query language like SQL.

This helped me understand that SQL and NoSQL are not exactly the same type of thing.

## 6. Types of Databases and Their Uses

### Relational databases
- Example: MySQL and PostgreSQL
- Organise data using tables.
- Useful for banking systems, hospitals and e-commerce applications.

### Document databases
- Example: MongoDB
- Store data as documents, often using JSON-like structures.
- Useful for user profiles, content management systems and product catalogues.

### Key-value databases
- Example: Redis
- Store information as key-value pairs.
- Useful for caching, sessions and fast lookups.

### Graph databases
- Example: Neo4j
- Organise data around nodes and relationships.
- Useful for social networks, recommendation systems and fraud detection.

### Time-series databases
- Example: InfluxDB
- Designed for data associated with timestamps.
- Useful for monitoring systems, sensors, weather information and financial measurements.

I also learned that time-series data can be stored in relational databases. However, specialised time-series databases are designed to handle this type of workload efficiently.

## What I Took Away From This Phase

This phase helped me understand the basic purpose of databases and the software used to manage them.

My main lessons were:

- A database is an organised collection of data.
- A DBMS is software used to manage databases.
- Applications use databases to store and retrieve information.
- Relational databases organise information into tables.
- NoSQL databases use different data models.
- SQL is a query language, while NoSQL describes a category of databases.
- Different database types are designed for different use cases.


