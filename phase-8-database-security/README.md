Phase 08 — Database Security

While learning how databases work, I realised that storing information correctly is only one part of building a reliable system. A database also needs to control who can access information, what they can do with it, and how that information is protected.

Authentication and Authorisation

I discovered that authentication and authorisation solve two different problems.

Authentication verifies the identity of someone trying to access a system. For example, when a user logs in with their email and password, the system checks whether those credentials belong to a valid user.

Authorisation comes after authentication. It determines what that user is allowed to do.

For example, a receptionist might be allowed to view appointments but not modify patient medical records.

In SQL, permissions can be managed using GRANT and REVOKE.

Understanding Access Control

Access control is the mechanism used to enforce decisions about who can access resources.

I learned about three important access control models:

Discretionary Access Control (DAC)

The owner or authorised controller of a resource can decide who gets access to it, within the system’s rules.

Mandatory Access Control (MAC)

Access is controlled by a central security policy. Users and resources may have security classifications, and access depends on those rules.

Role-Based Access Control (RBAC)

Permissions are assigned to roles rather than directly to every individual user.

For example, a hospital system could have Doctor, Receptionist and Administrator roles. Each role has its own permissions, and users receive permissions through their assigned roles.

This makes permission management easier, especially when an application has many users.

Database Encryption

I learned that encryption protects information by transforming readable data into a format that cannot easily be understood without the correct decryption key.

There are two important forms:

Encryption at rest protects information stored in database files or storage devices.

Encryption in transit protects information while it travels between systems, such as an application communicating with a database over a network.

I also discovered that encryption keys must be managed carefully because access to the keys can determine whether protected information can be decrypted.

SQL Injection

One important security problem I discovered is SQL Injection.

It happens when untrusted user input is allowed to interfere with the SQL commands an application sends to its database.

For example, building a SQL query by directly joining user input into a query string can create a security vulnerability.

The safer approach is to use parameterised queries or prepared statements.

Instead of treating user input as part of the SQL command, the database handles it as data.

This is an important practice when building backend applications.

Database Backups

I discovered that a database backup is a separate copy of database information that can be used when the original data is lost, damaged or corrupted.

There are three common backup approaches:

Full Backup: Copies the entire database.

Incremental Backup: Copies changes made since the previous backup.

Differential Backup: Copies changes made since the last full backup.

The main difference is the point from which each backup tracks changes.

Database Recovery

Database recovery is the process of bringing a database back to a correct and usable state after a failure.

For example, if a database crashes while a transaction is running, it must determine which transactions were committed and which were incomplete.

I connected this concept to something I learned in Phase 7: Write-Ahead Logging (WAL).

WAL helps the database recover after a crash by recording changes before the corresponding database pages are written.

During recovery, committed changes may need to be redone, while incomplete transactions may need to be undone.

What I Took Away

The biggest thing I discovered in this phase is that database security is not just about passwords.

A properly secured database needs to verify identities, control permissions, protect information through encryption, prevent unsafe queries, and have a recovery plan when something goes wrong.

Security and recovery are both important parts of building dependable backend systems.