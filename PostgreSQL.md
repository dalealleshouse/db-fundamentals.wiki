Completely Open Source

- Current incarnation of the project created in 1995
- Originally created at UC Berkeley in early 1970s
    * Interactive Graphics and Retrieval Systems or "Ingres"
    * Improved version launched in 1980s - post-ingres or Postgres for short
    * Project abandoned by UC Berkeley in 1993
    * Picked us as open source as Postgres95 in 1995
    * Renamed to PostgreSQL in 1996 when SQL support was added

Many domain specific plug ins
- Natural language processing
- multidimensional indexing
- geographic queries
- custom data types
- much more

ACID transactions
Built in stored procedures for many different languages
- Use with caution, you don't want to distribute business logic

PostgreSQL follows the SQL convention of calling relations TABLEs, attributes
COLUMNs, and tuples ROWs. For consistency, we will use this terminology, though
you may occasionally encounter the mathematical terms relations, attributes, and
tuples.

Partitioning is a struggle

[[<- BACK|Practice]] - [[NEXT ->|Redis]]
