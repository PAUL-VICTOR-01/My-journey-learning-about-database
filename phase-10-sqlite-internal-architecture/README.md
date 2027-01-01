Phase 10 — Understanding SQLite Internal Architecture

While learning about SQLite, I discovered that a database does much more behind the scenes than simply storing and retrieving information.

SQLite is an embedded relational database engine. Unlike PostgreSQL or MySQL in a typical client-server setup, SQLite runs inside the application itself and doesn’t require a separate database server.

This means an application can store its database in a local file on the device. For example, a mobile application can have its own database file to store user information, settings and other application data.

Understanding How SQLite Works Internally

I discovered that SQLite processes SQL statements through several stages before interacting with stored data.

When an SQL query is submitted, the tokeniser first breaks it into smaller pieces called tokens. The parser then checks whether those tokens follow SQL grammar and builds a representation of the query.

After that, the code generator converts the parsed query into bytecode instructions.

These instructions are executed by something called the Virtual Database Engine (VDBE). I understood the VDBE as the component responsible for carrying out the instructions generated from the SQL query.

Understanding How SQLite Organises and Accesses Data

Another important discovery was how SQLite manages records and the physical pages used to store them.

SQLite uses B-trees to organise table records and indexes, making it possible to locate information efficiently.

However, the B-tree does not handle everything itself. The Pager manages database pages, including moving pages between memory and storage and coordinating page changes during transactions.

I also learned about the Virtual File System (VFS). This acts as an interface between SQLite and the operating system, allowing SQLite to perform operations such as opening, reading, writing and locking database files.

In simple terms:

* B-tree organises and searches records.
* Pager manages database pages.
* VFS communicates with the operating system.

Understanding How SQLite Handles Changes

I discovered that SQLite needs mechanisms to protect database information when something goes wrong during a transaction.

One of these mechanisms is the rollback journal. It saves original information before changes are made, allowing SQLite to undo incomplete transactions when necessary.

SQLite also supports Write-Ahead Logging (WAL). Instead of immediately writing modified pages into the main database file, changes are first recorded in a separate WAL file.

A checkpoint later transfers committed changes from the WAL file into the main database file.

I also learned that SQLite uses recovery mechanisms to restore the database to a consistent state after an unexpected crash.

Connecting SQLite to ACID

Finally, I connected SQLite’s internal mechanisms to the ACID properties I had previously studied.

* Atomicity: A transaction either completes fully or is rolled back.
* Consistency: Database rules and constraints must remain valid.
* Isolation: Concurrent transactions are managed so they interact safely.
* Durability: Committed changes are protected against failures using SQLite’s storage and synchronisation mechanisms.

My Final Understanding

What I discovered is that SQLite is much more than a small database stored in a file.

It has an internal execution engine, a query-processing pipeline, data organisation structures, page management, file-system interfaces and transaction recovery mechanisms.

Understanding these components helped me see how a database takes an SQL statement, processes it, finds the required information and safely manages changes to stored data.