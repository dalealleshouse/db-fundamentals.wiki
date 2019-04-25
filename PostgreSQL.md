PostgreSQL is a *relational database*

Relational Database Commonalities:
- Built on set theory branch called *relational algebra*
- SQL is the interface language
    * The most successful functional language in existence 
- SQL queries are derived from *tuple relational calculus* (convertible to
    relational algebra)
- Implemented as two-dimensional tables (relations) with rows (tuples) and
    columns (attributes)
- Tables can join and morph into new more complex tables (thanks to mathematical
    basis in relational set theory)
- You don't need to know in advance how you will use the data
- Design first - then enter data that conforms to the definition
- Data invariants are enforced via constraints

> #### Aside
>
> It's beyond annoying that SQL and relational algebra have different
> nomenclature:
>
> | Relational Algebra  | SQL       |
> |-------------------- |-----      |
> | relation            | table     |
> | attribute           | column    |
> | tuple               | row       |


Backstory
- Completely Open Source
- Originally created at UC Berkeley in early 1970s
    * Interactive Graphics and Retrieval Systems or "Ingres"
    * Improved version launched in 1980s - post-ingres or Postgres for short
    * Project abandoned by UC Berkeley in 1993
    * Picked us as open source as Postgres95 in 1995
    * Renamed to PostgreSQL in 1996 when SQL support was added

Attributes
- Horizontal scale and sharding are notoriously difficult
    * Intended to run as a single server with no partition tolerance
- Trade-offs
    * CAP - Forgoes partition tolerance
    * PACELC - Consistency over Latency
    * ACID (not all relational databases are ACID complaint e.g. MySQL)

Extras
- Many domain specific plug ins
    * Natural language processing
    * multidimensional indexing
    * geographic queries
    * custom data types
    * much more
- Built in stored procedures for many different languages
    * Use with caution, you don't want to distribute business logic
        
#### Exercise 1
... fill this in ...


More Resources for the Brave and True:
- Theory and Practice of Relational Algebra: Transforming Relational Algebra to
    SQL
    https://www.amazon.com/Theory-Practice-Relational-Algebra-Transforming/dp/3847326848/ref=sr_1_3

[[<- BACK|Practice]] - [[NEXT ->|Redis]]
