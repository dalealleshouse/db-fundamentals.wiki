ACID and BASE represent design philosophies at opposite ends of the
consistency-availability spectrum.

## ACID Consistency Model

> #### Aside
>
> ACID is often times used as a synonym for transaction. However, some systems
> offer ACID transaction guarantees and some do not.

<pre>
    <b>A</b>tomicity
    <b>C</b>onsistency
    <b>I</b>solation
    <b>D</b>urability
</pre>

ACID defined:
- **Atomic**: All operations within a transaction succeed as a whole or every
    operation is rolled back. This is highly correlated with linearizability or
    sequential consistency.
- **Consistent**: Transactions always begin and end in a consistent state
    (consistent meaning conforming to constraints)
- **Isolated**: Every transaction is necessarily isolated from all other
    ensuring that consumers are guaranteed to never receive data in an
    intermediate state.
- **Durable**: The results of applying a transaction are guaranteed to be
    written to permanent storage

> #### Aside
>
> The *C* in ACID is an entirely different concept than Consistency as described
> by CAP


Implications:
- Consistency is prioritized over all other non functional requirements
    (performance, throughput, partition tolerance, availability, etc..)
- Requires sophisticated locking mechanisms.
- Horizontal scale and redundancy are necessarily complex.

> #### Aside
>
> It's important to consider CAP and PACELC in conjunction with transactions.
> Transactions necessarily prioritize CAP consistency. As learned in the
> previous sections, this has some fairly profound implications.

## BASE Consistency Model
The BASE consistency model is the conceptual opposite of ACID.

<pre>
    <b>B</b>asically
    <b>A</b>vailable
    <b>S</b>oft-State
    <b>E</b>ventual consistancy
</pre>

Guarantees of BASE:
- **Basically Available**: The system always responds to requests.
- **Soft-State**: Writes are queued in memory and written in batches.
- **Eventual Consistency**: It is assumed that all replicas will become
    consistent at some point.

Implications:
- Availability and Performance are prioritized over consistency
- On rare occasions (think Black Swan) data loss is possible in the event of a
    system failure.
- Simple to horizontally scale and replicate.
- Users will always get a response; however, it may consist of stale data.

> #### Aside
>
> The chosen consistency model has profound implications on the way applications
> are written. It's of the utmost important that developers understand and
> compensate for trade offs.

## Understand Your Requirements
Transactions are one of the most useful services provided by database management
systems. However, the trade offs required to realize true transactions are
significant.

For the specific system in question:
- What are the implications of inconsistent data?
- What are the implications of latent data?
- What are the implications of unavailable data?

In short, one must consider what will happen if the partial results of a
transaction are persisted or if a consumer receives intermediate transaction
result.

> #### Quiz 3
>
> 1. Which consistency model is better: ACID or BASE?
>
> 2. Consider a banking system that maintains financial accounts. Below is the
>    SQL code for transferring money from one account to another. 
>
>     ```sql
>     BEGIN TRANSACTION
>     UPDATE accounts SET balance = balance -1000 WHERE account_num = 138
>     UPDATE accounts SET balance = balance +1000 WHERE account_num = 1138
>     // assume there is error handling to roll back transaction here...
>     COMMIT TRANSACTION
>     ```
>
>     Assume there is a system failure after the first operation.
>
>     1. What is the result if the database supports ACID transactions.
>     1. What is the result if the database has a BASE consistency model.

[[Answers 3]]

[[<- BACK|PACELC Theorem]] - [[NEXT ->|Relational Databases]]
