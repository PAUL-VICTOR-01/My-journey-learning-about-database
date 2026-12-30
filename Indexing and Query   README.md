# 06 — Indexing and Query Optimisation

Exploring how databases organise information, retrieve records efficiently and improve query performance.

**Status:** Completed · **Focus:** Database Indexing and Performance

## What I wanted to understand

In the previous phase, I explored what happens inside a DBMS when an SQL query is submitted.

I learned about query processing, optimisation and execution.

But I wanted to understand something further:

**How does a database find specific records efficiently when dealing with a large amount of data?**

This led me to explore database indexes, tree structures and query execution plans.

## What I discovered

**01. B-Trees**

I discovered that B-trees are self-balancing tree structures that help databases organise and locate information efficiently.

Instead of checking records one after another, a database can follow an organised search path to locate the required information.

**02. B+ Trees**

I learned that B+ trees are a variation of B-trees commonly used in database indexing.

Their internal nodes guide searches, while their leaf nodes contain the data entries. The leaf nodes are also linked, making it easier to retrieve ordered records and perform range queries.

**03. Database Indexes**

An index helps a database locate records without scanning an entire table.

I explored how indexes can be created using SQL and discovered that although they improve data retrieval, they require additional storage and maintenance when records are inserted, updated or deleted.

**04. Query Execution Plans**

I learned that a query execution plan describes how a database intends to execute an SQL query.

Using `EXPLAIN` in MySQL, developers can inspect the planned execution strategy and understand whether the database intends to use an index or perform a table scan.

**05. Database Performance**

I discovered that database performance depends on more than just indexes.

Query design, memory, table size and concurrent operations can all affect performance.

I also explored the N+1 query problem, where an application performs unnecessary repeated queries instead of retrieving related information more efficiently.

## My biggest discoveries

- Database tree structures help organise information for efficient searching.
- B+ trees are particularly useful for range queries.
- Indexes improve data retrieval but come with storage and maintenance costs.
- The database does not always need to use an index.
- `EXPLAIN` helps developers understand query execution strategies.
- Poorly designed queries can create unnecessary database operations.
- Database performance requires balancing efficient reads, writes and resource usage.

## What changed in my understanding

Before this phase, I understood indexes mainly as a way of making database searches faster.

I now understand that there are data structures behind indexing, and that the database must decide how best to retrieve information.

I also discovered that creating indexes everywhere is not necessarily good database design. They must be used thoughtfully because improving read performance can introduce additional costs during write operations.

Understanding these concepts gives me a better foundation for building applications that work efficiently with larger datasets.

---

**NEXT PHASE →** Phase 07 — To be confirmed from my learning roadmap.
