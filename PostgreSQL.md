PostgreSQL is a relational database

Backstory
- Originally created at UC Berkeley in early 1970s
    * Interactive Graphics and Retrieval Systems or "Ingres"
    * Improved version launched in 1980s - post-ingres or Postgres for short
    * Project abandoned by UC Berkeley in 1993
    * Picked us as open source as Postgres95 in 1995
    * Renamed to PostgreSQL in 1996 when SQL support was added
- PostgreSQL Licence (similar to BSD or MIT)

What You Need to Know
- Horizontal scale is notoriously difficult
    * Intended to run as a single server with no partition tolerance
    * It is possible to horizontally scale via sharding
- Trade-offs
    * CAP - Forgoes partition tolerance
    * PACELC - Consistency over Latency
    * ACID (not all relational databases are ACID complaint e.g. MySQL)

> #### Aside
>
> Sharding is splitting up a large table into several smaller tables that run on
> different databases that share nothing. A common scenario is to split up data
> geographically.

Extras
- Many domain specific plug ins
    * natural language processing
    * multidimensional indexing
    * geographic queries
    * custom data types
    * much more
- Built in stored procedures for many different languages
    * Use with caution, you don't want to distribute business logic
- Support for JSON data
    * Store data similar to document databases
    * No features associated with document databases, it's simply JSON stored in
        a relational table
        
> #### Exercise 1
> ... fill this in ...

More Resources for the Brave and True:
- Postgres Docs: https://www.postgresql.org/
- Postgres Repo: https://github.com/postgres/postgres

[[<- BACK|Practice]] - [[NEXT ->|Redis]]
