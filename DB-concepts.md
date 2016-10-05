# RELATIONAL

**Atomicity** requires that each transaction be "all or nothing": if one part of the transaction fails, then the entire transaction fails, and the database state is left unchanged. An atomic system must guarantee atomicity in each and every situation, including power failures, errors, and crashes.

**Consistency** in database systems refers to the requirement that any given database transaction must change affected data only in allowed ways. The consistency property ensures that any transaction will bring the database from one valid state to another. Any data written to the database must be valid according to all defined rules, including constraints, cascades, triggers, and any combination thereof.  Your databases will never see a partially completed transaction. This is true even if your application fails while there are in-progress transactions. If the application or system fails, then either all of the database changes appear when the application next runs, or none of them appear.

**Isolation** The isolation property ensures that the concurrent execution of transactions results in a system state that would be obtained if transactions were executed serially, i.e., one after the other. Providing isolation is the main goal of concurrency control. Depending on the concurrency control method (i.e., if it uses strict - as opposed to relaxed - serializability), the effects of an incomplete transaction might not even be visible to another transaction. For example, when a user is creating a Purchase Order and has created the header, but not the Purchase Order lines, is the header available for other systems/users, carrying out concurrent operations (such as a report on Purchase Orders), to see?.  The isolation property ensures that the concurrent execution of transactions results in a system state that would be obtained if transactions were executed serially.

**Durability** Once committed to your databases, your modifications will persist even in the event of an application or system failure. Note that like isolation, your durability guarantee can be relaxed.  To defend against power loss, transactions (or their effects) must be recorded in a non-volatile memory.

# NOSQL

## MongoDB

**Atomicity**
In MongoDB, a write operation is atomic on the level of a single document, even if the operation modifies multiple embedded documents within a single document. Write operations are atomic with respect to a single document; i.e. if a write is updating multiple fields in the document, a reader will never see the document with only some of the fields updated.

Using the $isolated operator, a write operation that affects multiple documents can prevent other processes from interleaving once the write operation modifies the first document. This ensures that no client sees the changes until the write operation completes or errors out.

An isolated write operation does not provide “all-or-nothing” atomicity. That is, an error during the write operation does not roll back all its changes that preceded the error.

**Isolation** Read uncommitted is the default isolation level and applies to mongod standalone instances as well as to replica sets and sharded clusters.

**Durability** For a single mongod server, a write operation is considered durable when it has been written to the server’s journal file. For a replica set, a write operation is considerable durable once the write operation is durable on a majority of voting nodes in the replica set; i.e. written to a majority of voting nodes’ journal files.