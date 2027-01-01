Phase 09 — Scalability and Distributed Databases

As I learned more about databases, I realised that having a database that works correctly is not enough when an application starts growing.

A system that handles a few hundred users might struggle when it has hundreds of thousands or millions of users.

This made me explore how databases distribute data, share workloads and remain available when individual servers fail.

Database Replication

I discovered that replication is the process of keeping copies of database data across multiple database servers.

For example, an application can have a primary database that handles writes while replica databases handle read requests.

This allows read workloads to be distributed instead of sending every request to one server.

Replication also provides additional copies of data that can support availability and recovery.

One thing I learned is that replicas may not always receive updates immediately. This delay is known as replication lag.

Database Sharding

Replication creates copies of data, but sharding solves a different problem.

Sharding involves splitting a large dataset into smaller portions and distributing those portions across different database servers.

For example, a system with millions of customer records could distribute them across several servers based on customer IDs.

I also discovered the concept of a sharding key. This is the value used to determine which shard should store a particular record.

The important difference is that replication copies data, while sharding distributes different portions of data.

Database Partitioning

Partitioning involves dividing a large database table into smaller sections called partitions.

For example, an orders table containing millions of records could be divided according to the year each order was created.

This allows the database to focus on relevant partitions when processing certain queries.

I learned about three common partitioning methods:

* Range partitioning: Divides records according to ranges of values, such as dates.
* List partitioning: Divides records according to specific values, such as countries.
* Hash partitioning: Uses a hash function to distribute records across partitions.

I also discovered that partitioning and sharding are related but not identical. Partitioning divides a table, while sharding distributes data across database servers.

Database Clustering

Clustering involves connecting multiple database servers so they operate as a coordinated system.

Each individual server participating in a cluster is called a node.

Depending on the architecture, nodes can share workloads, replicate data and help maintain availability.

I discovered that clustering is a broader database architecture. It doesn’t necessarily mean every server stores an identical copy of the database.

Database Failover

I learned that even well-designed database systems can experience server failures.

Failover is the process of switching operations from an unavailable database server to another available server.

For example, if a primary database becomes unavailable, a properly configured standby server can take over its responsibilities.

I also discovered that replication and failover often work together.

Replication helps maintain another copy of the data, while failover allows another server to take over when needed.

However, failover does not automatically guarantee zero data loss. That depends on how replication and recovery are configured.

Database Connection Pooling

One interesting thing I discovered is that repeatedly opening and closing database connections can create unnecessary overhead.

Connection pooling solves this by maintaining a collection of reusable database connections.

When an application needs to communicate with the database, it requests an available connection from the pool. Once the operation is complete, the connection can be returned for another request.

I also explored how Go’s database/sql package supports connection pooling through settings such as:

* SetMaxOpenConns()
* SetMaxIdleConns()

These settings help control how many connections an application can maintain and reuse.

What I Took Away

The biggest thing I discovered in this phase is that database scalability involves more than increasing storage or upgrading hardware.

A scalable database system needs ways to distribute workloads, organise large datasets, coordinate servers, handle failures and manage connections efficiently.

Understanding these concepts has also helped me see how databases fit into larger backend and distributed system architectures.