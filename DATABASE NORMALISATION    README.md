

# 04 — Database Normalisation

Understanding how to organise data properly, reduce unnecessary duplication and maintain consistency in relational databases.

**Status:** Completed · **Focus:** Database Design

---

## What I wanted to understand

I wanted to understand why simply creating tables and connecting them with foreign keys isn't enough to produce a good database design.

I discovered that how information is distributed across tables matters just as much as the relationships between them.

## What I discovered

**01. First Normal Form (1NF)**

Each field should contain a single value. Storing multiple phone numbers or courses in one field makes information harder to manage.

**02. Second Normal Form (2NF)**

Non-key attributes should depend on the entire composite key, not just a part of it. This introduced me to partial dependencies.

**03. Third Normal Form (3NF)**

I learned to identify transitive dependencies, where a non-key attribute depends on another non-key attribute.

**04. Boyce-Codd Normal Form (BCNF)**

I discovered a stricter dependency rule: every determinant must be a superkey.

**05. Database Anomalies**

Poor database design can introduce three problems:

- Insertion anomaly — difficulty adding information independently.
- Update anomaly — inconsistent information when repeated values aren't updated everywhere.
- Deletion anomaly — unintentionally losing useful information when deleting a record.

**06. Denormalisation**

I learned that controlled duplication can sometimes improve read performance. Normalisation and performance must be balanced carefully.

## Practical exploration

I used a hospital management example to understand how related information can be separated.

Instead of repeatedly storing patient details inside appointment records, I can keep patient information in its own table and reference it through a foreign key.

```sql
CREATE TABLE Patients (
    Patient_ID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL
);

CREATE TABLE Appointments (
    Appointment_ID INT PRIMARY KEY,
    Patient_ID INT,
    Appointment_Date DATE,
    FOREIGN KEY (Patient_ID)
        REFERENCES Patients(Patient_ID)
);
```

## My biggest takeaway

I initially thought good database design was simply about creating tables and connecting them.

Now I understand that it also involves controlling dependencies, protecting data integrity and making deliberate decisions about duplication.

The goal isn't to make every record independent. It's to establish the right relationships without introducing unnecessary dependencies.

---

**NEXT PHASE →** Database Indexing & Query Performance

