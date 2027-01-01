07. Database Transactions

Exploring how databases manage operations, handle simultaneous requests, and protect information when unexpected failures occur.

Status: Completed
Focus: Transaction Management & Reliability

What I wanted to understand

I wanted to understand how databases handle multiple operations without allowing conflicting changes to damage the information stored inside them.

I discovered that databases need more than SQL queries to operate reliably. They also need mechanisms to coordinate transactions, manage access to shared data, and recover from failures.

What I discovered

Transactions and ACID

A transaction groups database operations into a single logical unit of work. I explored the four ACID properties and how they help maintain reliable operations:

* Atomicity — a transaction succeeds completely or is rolled back.
* Consistency — a transaction preserves database rules.
* Isolation — concurrent transactions are controlled so they don’t interfere incorrectly.
* Durability — committed changes survive failures.

Locks and Deadlocks

I discovered that databases use locks to control access to data while transactions are running.

The Lock Manager keeps track of these locks and coordinates transactions that need the same resources.

I also explored deadlocks, where transactions end up waiting for one another. A database can detect these using a Wait-for Graph and resolve them, often by rolling back a transaction.

Isolation Levels

I explored how databases control the visibility of changes between concurrent transactions. Different isolation levels provide different balances between consistency and concurrency.

MVCC — Multi-Version Concurrency Control

This introduced me to an interesting approach to concurrency.

Instead of forcing every reader to wait for a writer, MVCC allows transactions to access appropriate versions of data.

I discovered that a database can preserve older versions for active readers while newer changes are being made. Once those older versions are no longer needed, they can be cleaned up.

Write-Ahead Logging (WAL)

I learned that databases maintain a log of changes before writing the corresponding modified data pages to their main storage.

This provides recovery information if the system crashes.

Crash Recovery

I explored how databases recover after unexpected failures.

I discovered two important recovery operations:

* Redo — reapply changes from committed transactions when necessary.
* Undo — reverse incomplete transactions when necessary.

I also learned about checkpoints, which help reduce the amount of work required during recovery.

Something that changed my thinking

I initially thought that recovering a database simply meant keeping a backup and restoring it whenever something went wrong.

I now understand that database recovery is more involved.

A backup provides a saved copy of data, while transaction logs help recover changes made after that backup.

Both can work together to restore a database to a more recent consistent state.

My engineering takeaway

A database isn’t reliable simply because it can store and retrieve information.

It must also handle simultaneous operations, prevent conflicting changes, preserve committed transactions, and recover when something unexpected happens.

Understanding these mechanisms helped me see how databases maintain reliability behind the SQL queries developers write.

⸻

