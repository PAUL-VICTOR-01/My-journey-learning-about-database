

# 05 — Database Internals and Architecture

Exploring what happens inside a Database Management System (DBMS), from receiving SQL queries to executing operations and storing data on disk.

**Status:** Completed · **Focus:** Database Architecture

---

## What I wanted to understand

I already understood how to write SQL queries and organise information into relational tables.

But I wanted to understand something deeper:

**What actually happens inside a database after I submit a query?**

I discovered that a DBMS is made up of different internal components, each responsible for processing requests, managing transactions, controlling memory and handling data storage.

## What I discovered

**01. Query Processing**

A database doesn't immediately execute an SQL statement. It passes the request through different processing components before returning the results.

**02. Client and Network Layer**

Applications communicate with database servers through network connections and communication protocols. I also explored connection pooling and why applications reuse database connections.

**03. Tokenisation**

Before SQL can be properly interpreted, it is broken into smaller meaningful units called tokens, including keywords, identifiers, operators and literals.

**04. Parsing and Parse Trees**

The parser examines how SQL tokens are arranged and checks their grammatical structure. I also discovered how parse trees represent the structure of SQL statements.

**05. Query Optimisation**

A query can have multiple execution strategies. The optimiser evaluates available options and selects an efficient execution plan based on estimated costs.

**06. Query Execution Engine**

The execution engine carries out the selected execution plan through operations such as filtering, joining, sorting and retrieving records.

**07. Transaction Manager**

I explored how transactions are coordinated, including commits and rollbacks. This introduced me to the ACID properties: Atomicity, Consistency, Isolation and Durability.

**08. Concurrency Manager**

Databases handle multiple transactions simultaneously. Concurrency control helps prevent conflicting operations through mechanisms such as locks and isolation levels.

**09. Recovery Manager**

I learned how databases recover from failures using transaction logs, checkpoints, rollback and redo operations.

**10. Storage Engines**

Storage engines determine how database information is managed and retrieved. I explored MySQL engines such as InnoDB and MyISAM and their differences.

**11. Buffer Manager**

The buffer manager manages database pages in memory. I learned about cache hits, cache misses and why accessing data already in RAM can avoid additional disk reads.

**12. Disk Storage Manager**

This component handles persistent storage operations, including organising, allocating, reading and writing database data.

**13. How Data Is Stored on Disk**

I discovered that databases don't generally store every record as an independent file. Records are organised into structures within database storage files.

**14. Database Pages and Blocks**

Database pages provide manageable units for transferring and organising data between memory and storage. I also explored page headers, records, free space and slot directories.

## My biggest discoveries

- SQL execution involves several internal processing stages.
- Tokenisation and parsing perform different jobs.
- The query optimiser chooses an execution strategy; the execution engine carries it out.
- Transactions need ACID properties to maintain reliable operations.
- Concurrency control helps databases handle simultaneous users safely.
- Recovery mechanisms help protect database consistency after failures.
- Memory management plays an important role in database performance.
- Database records are organised into pages for efficient storage and retrieval.

## What changed in my understanding

Before this phase, I mostly viewed a database as a place where applications send SQL commands to store and retrieve information.

I now understand that there is an entire architecture working behind those commands.

From the moment a request reaches the database server, different components interpret, optimise and execute it while other components manage transactions, memory, concurrency, recovery and physical storage.

Understanding these internal processes gives me a better foundation for designing and working with database-driven applications.

---

**NEXT PHASE →** Phase 06 — Database Transactions and Concurrency Control

