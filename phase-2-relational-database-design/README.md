# Phase 2: Relational Database Design

## Introduction

In this phase, I learned how relational databases organise information, identify records and connect related tables.

I focused on understanding the concepts behind database design before moving into writing SQL queries.

## 1. Tables, Rows and Columns

A table stores related information.

- A row represents one record.
- A column represents one attribute or piece of information.
- Each row contains values for the columns defined in the table.

For example, a Students table could contain Student_ID, Name, Email and Date_of_Birth.

I learned that rows run horizontally while columns run vertically.

## 2. Entities and Attributes

An entity is a real-world object or concept that we want to store information about.

Examples:
- Student
- Patient
- Doctor
- Course

Attributes are the properties that describe an entity.

For example, a Student entity could have Student_ID, Name, Email and Date_of_Birth as attributes.

I learned that an entity generally becomes a table, while its attributes become columns.

## 3. Primary Keys

A primary key is a column, or combination of columns, that uniquely identifies each record in a table.

Important rules:
- A primary key must be unique.
- It cannot contain NULL values.
- A table has one primary key constraint, although that key can contain multiple columns.

For example, Student_ID can identify each student uniquely.

I initially thought a table could have multiple primary keys, but I learned that it can have only one primary key constraint. However, that key can be made up of more than one column.

## 4. Foreign Keys

A foreign key is a column, or combination of columns, that references a key in another table, usually its primary key.

It helps establish relationships between tables and maintain referential integrity.

For example, if a Students table contains Student_ID, a related table could use Student_ID as a foreign key to identify which student a record belongs to.

I also learned that a table can contain multiple foreign keys.

## 5. Superkeys and Candidate Keys

A superkey is any column or combination of columns that can uniquely identify a record.

A candidate key is a minimal superkey. This means it uniquely identifies a record without having unnecessary columns.

A table can have multiple candidate keys.

One candidate key is selected as the primary key, while the remaining candidate keys are called alternate keys.

## 6. Surrogate Keys and Natural Keys

A surrogate key is an identifier created by the system rather than taken from real-world information.

For example, a Student_ID generated automatically by a database.

A natural key uses existing real-world information that can uniquely identify a record, such as an email address.

I learned that a natural key can be a candidate key, and a surrogate key can also be a candidate key if it uniquely identifies records.

The important difference is where the identifier comes from.

## 7. Data Types

Data types determine what kind of information a column can store.

Some examples I learned include:

- INT: Whole numbers.
- VARCHAR: Variable-length text.
- CHAR: Fixed-length text.
- TEXT: Longer text.
- DECIMAL: Exact numeric values, useful for money.
- DATE: Dates without a time.
- DATETIME or TIMESTAMP: Date and time values.
- BOOLEAN: True or false values.

I learned that VARCHAR(255) means the text can contain up to 255 characters, not that every value must contain exactly 255 characters.

I also learned that a person's date of birth normally needs DATE rather than DATETIME because the time of birth is not necessarily required.

## 8. Entity Relationship Diagrams (ERDs)

An Entity Relationship Diagram is a visual representation of a database design.

It shows:
- Entities.
- Attributes.
- Primary keys.
- Foreign keys.
- Relationships between entities.

I understood that an ERD acts like a blueprint before creating the actual database tables.

## 9. Relationships and Cardinality

Relationships describe how records in one table are connected to records in another table.

I learned three main relationship types:

### One-to-One (1:1)

One record in a table is associated with one record in another table.

### One-to-Many (1:N)

One record in a table can be associated with multiple records in another table.

For example, one student can have multiple medical records, depending on the database design.

### Many-to-Many (M:N)

Multiple records in one table can be associated with multiple records in another table.

For example:
- One student can enrol in multiple courses.
- One course can have multiple students.

I learned that relational databases usually implement many-to-many relationships using a junction table.

For example, a Student_Courses table can contain Student_ID and Course_ID as foreign keys.

These columns can also form a composite primary key, preventing the same student-course combination from being recorded twice.

The junction table breaks the many-to-many relationship into two one-to-many relationships.

## 10. Strong and Weak Entities

A strong entity can be identified independently using its own key.

A weak entity depends on another entity, called its owner entity, for identification.

For example, a Patient could be a strong entity, while a Medical Record could be a weak entity if its identification depends on the patient and a partial key.

I learned an important distinction: having a foreign key does not automatically make an entity weak. An entity can have a foreign key and still be strong if it has its own independent identifier.

## What I Took Away From This Phase

This phase helped me understand how relational databases are structured and how different tables connect.

My main lessons were:

- Tables contain rows and columns.
- Entities represent things we want to store information about.
- Attributes describe entities.
- Primary keys uniquely identify records.
- Foreign keys connect related tables.
- Candidate keys and superkeys help identify records.
- Surrogate and natural keys have different origins.
- Data types determine what a column can store.
- ERDs help visualise database structures.
- Relationships describe how tables connect.
- Junction tables implement many-to-many relationships.
- Strong and weak entities differ in how they are identified.

