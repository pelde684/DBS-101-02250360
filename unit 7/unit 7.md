# Unit VII: Transactions, Concurrency Control and Recovery Systems

## 7.1 Simple Transaction Models

A transaction is a sequence of database operations performed as a single logical unit of work. A transaction may consist of one or more SQL statements such as INSERT, UPDATE, DELETE, or SELECT. The purpose of a transaction is to ensure that database operations are completed correctly and consistently.

For example, when money is transferred from one bank account to another, the amount must be deducted from one account and added to the other. Both operations should either complete successfully or not occur at all.

### Example

![alt text](image.png)

# 7.2 Transaction Atomicity, Isolation and Durability

Transactions follow important properties that ensure reliable database operations.

### Atomicity

Atomicity means that all operations within a transaction are completed successfully, or none of them are performed.

### Isolation

Isolation ensures that transactions execute independently without interfering with one another.

### Durability

Durability guarantees that once a transaction is committed, its changes are permanently stored even if the system crashes.

### Example

![alt text](image-1.png)

# 7.3 Transaction Isolation Levels

Isolation levels determine how transactions interact when executed simultaneously.

### Types of Isolation Levels

1. Read Uncommitted
2. Read Committed
3. Repeatable Read
4. Serializable

### Read Uncommitted

Allows transactions to read uncommitted changes made by other transactions.

### Read Committed

Only committed data can be read.

### Repeatable Read

Ensures that repeated reads return the same result during a transaction.

### Serializable

Provides the highest level of isolation and prevents concurrency issues.


# 7.4 Serializability

Serializability is a property that ensures concurrent transactions produce the same result as if they were executed one after another.


### Benefits

* Maintains consistency
* Prevents incorrect results
* Supports safe concurrency



# 7.5 Lock-Based Protocols

Lock-based protocols control access to data items during transactions.

### Types of Locks

#### Shared Lock (S)

Allows multiple transactions to read the same data simultaneously.

#### Exclusive Lock (X)

Allows only one transaction to modify a data item.


### Advantages

* Prevents data conflicts
* Ensures consistency
* Supports concurrent execution



# 7.6 Deadlock Handling

A deadlock occurs when two or more transactions wait indefinitely for resources held by one another.




### Deadlock Handling Methods

* Deadlock Prevention
* Deadlock Detection
* Deadlock Recovery



# 7.7 Concurrency Control Mechanisms

Concurrency control ensures that multiple users can access the database simultaneously without causing inconsistencies.

### Common Mechanisms

#### Lock-Based Concurrency Control

Uses shared and exclusive locks.

#### Timestamp-Based Concurrency Control

Orders transactions according to timestamps.

#### Optimistic Concurrency Control

Assumes conflicts are rare and checks for conflicts before committing.

### Benefits

* Maintains data integrity
* Improves database reliability
* Supports multi-user environments


# 7.8 Recovery Algorithms

Recovery algorithms help restore the database after failures such as system crashes or power outages.

### Types of Recovery

#### Log-Based Recovery

Records all changes in a log file before updating the database.

#### Checkpoint Recovery

Periodically saves the current database state to reduce recovery time.



### Benefits

* Protects against data loss
* Maintains consistency
* Enables system recovery



# 7.10 Remote Backup Systems

Remote backup systems store copies of database data at a separate location. These backups help recover data in case of hardware failures, disasters, or accidental data loss.

### Advantages

* Disaster recovery
* Data protection
* Business continuity
* Reduced downtime

### Example

```text
Primary Database
        ↓
Remote Backup Server
        ↓
Recovery When Needed
```

### Common Backup Methods

* Full Backup
* Incremental Backup
* Differential Backup
* Cloud Backup




