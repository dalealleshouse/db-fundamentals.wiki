# Answers Quiz 3

1. Which consistency model is better: ACID or BASE?
> I dare you ask such a question! I am an engineer and therefore I evaluate
> trade offs in the context of the system in question. It's nonsensical to make
> value judgements about a consistency model outside of an application context.
> I say good day to you!

2. Consider a banking system that maintains financial accounts. Below is the SQL
   code for transferring money from one account to another. 

    ```sql
    BEGIN TRANSACTION
    UPDATE accounts SET balance = balance -1000 WHERE account_num = 138
    UPDATE accounts SET balance = balance +1000 WHERE account_num = 1138
    // assume there is error handling to roll back transaction here...
    COMMIT TRANSACTION
    ```

    Assume there is a system failure after the first operation.

    1. What is the result if the database supports ACID transactions.
    > Neither of the operations will be persisted so it's perfectly safe to run
    > the transaction again once the system comes back up.
    1. What is the result if the database has a BASE consistency model.
    > The result is largely undefined. If the data is written to disk before the
    > failure, then the first operation *may* be persisted. The data will need
    > to be manually repaired.

[[Go Back|ACID vs BASE#quiz-1]]
