A few notes about this section:
- This is a response to specific questions
- This is an important topic that everyone should grasp before trying to model
    data; however, it *may* not be germane to choosing a database solution.
- Feel free to skip this section in the event of limited interest 

> NOTE
>
> This following is a generalized description of how databases (both relational
> and NoSQL) store data. Relational database nomenclature (eg table, row, etc..)
> is used due to it's commonality. The concepts are easily transferable to
> collections, documents, etc...
>
> A basic understanding of standard data structures is assumed.
>
> As is this workshop's custom, minutia is neglected for the sake of brevity..

Heaps
- By default table data is stored in a *Heap*.
- Don't get confused, heap has a few different meanings
    * Not min/max heap data structures typically used for priority queues
    * MySQL has a Heap Table which is a held in memory. This is unrelated.
- Similar to heap memory data structure
- A collection of records with no pre-defined order
- Any table without a primary key is stored in a heap
- Lighting fast insert operations
    * New records are simply appended to the end of the heap
- Search operations are abysmal
    * Searching requires examining each record stored in the heap
    * ![O(n)](https://latex.codecogs.com/gif.latex?O(n)) operation

Index Organized Tables
- Adding a *Clustered Index* orders the data
- All data is stored sorted by the clustered index
- Slightly slower inserts
    * Data must be inserted at the appropriate location
- Search operations involving the primary key are lighting fast
    * Sorted data facilitates a binary search algorithm
    * ![O(log n)](https://latex.codecogs.com/gif.latex?O(\log_{2}n)) operation
- Search operations that do not involve a clustered index are still abysmal
    * ![O(n)](https://latex.codecogs.com/gif.latex?O(n)) operation

Indexes
- Sometimes referred to as *non-clustered* or *secondary* indexes
- Independent data structures stored separately from table data
    * Stores indexed data in an easily searchable structure along with pointers
        to data rows
    * Slightly slower than clustered indexes because of memory cache
        inefficiencies associated with following pointers
- Popular types of indexes:
    * B Tree
        - Most common
        - ![O(logn)](https://latex.codecogs.com/gif.latex?O(\log_{2}n)) search
        operations
    * Hash
        - Typical use case is unique indexes
        - ![O(1)](https://latex.codecogs.com/gif.latex?O(1)) look up operations
    * Full Text
        - Typical search engine style searches
        - Matches similar words and phrases
    * Geo
        - Supporting various geographically based queries (e.g. what is close to
            this location)
- Operation speed is dependant on the type of index 
- Insert/Update operations get slower the more indexes that are added
    * Indexes must all be updated independently of the table

> #### Quiz 4
>
> 1. Why do databases have a restriction of a single clustered index per table?
>
> 1. What is the theoretical limit to the number of indexes that can be placed
>    on a table.

[[Answers 4]]


More Resources for the Brave and True:
- Introduction to Algorithms, 3rd Edition
    https://www.amazon.com/Introduction-Algorithms-3rd-MIT-Press-dp-0262033844/dp/0262033844
- Let's Build a Simple Database by Connor Stack
    https://cstack.github.io/db_tutorial/
- Postgres Repo: https://github.com/postgres/postgres
- MongoDB Repo: https://github.com/mongodb/mongo

[[<- BACK|ACID vs BASE]] - [[NEXT ->|Relational Database Generalities]]

