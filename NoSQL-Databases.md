NoSQL is particularly difficult to define because because the term has become
horribly overloaded.

> #### Key Concept
>
> It's difficult to make any generalized statement about NoSQL. *Every* single
> generality has an exception. Statements in this section should be thoroughly
> scrutinized for your specific use case.

- NoSQL typically refers to any data store that is not relational
- Some data stores classified as NoSQL actually support SQL (e.g. Cassandra)
- Schema-free (possibly schema-flexible is more appropriate)
- Data is stored in a blob
    * ACID is less critical because data for a single record is stored in a
        single document
- Relations between collections are problematic

Types of NoSQL (non-exhaustive)
- Wide Column Stores (Semi-schematic) - HBase, Cassandra, Google Big Table
    * Most similar to relational databases
    * Tables with declared column families
    * Popular "big data" solutions - Map Reduce out of the box
- Key Value Stores - REDIS, ectcd, riak, MemcacheDB, Voldermort
    * Basically a hash table
    * Query only by key
- Full Text Catalogs - Solr, Elasticsearch
    * Search engine style queries
- Graph Databases - Neo4j
    * Focus on relationship rather than data
    * Neo4j supports ACID transactions
- Document Stores - MongoDB, RavenDB, CouchDB
    * Often times the terms "NoSQL" and "Document Store" are used synonymously
    * Specialized key value stores
    * Flexible queries and indexes
    * Popular with dev community

Trade-offs:
- CAP - Availability and partition tolerance is prioritized
- PACELC - Latency over Consistency
- BASE

Advantages:
- Designed for Web Scale (throughput is prioritized)
- Typically easy to implement and configure
- Flexible data models
- Complex queries are trivial (assuming all desired data is stored in a single
    entity)
- Little to no impedance (data is stored the way it's used)

Shortcomings:
- Non-standard query language
- Projections that span collections is difficult
- Maintaining data invariants is the developers responsibility
- Advanced aggregations are problematic

> #### Quiz 6
>
> Which of the following requirements are generally best served by NoSQL
> databases
>
> - Diverse reporting
> - Postmodern neo-Marxist's university domination
> - Strict enforcement of data integrity
> - High availability
> - Semi-structured data
> - Object persistence
> - ACID transactions
> - Perpetuating modernist dogma
> - High throughput (thousands of request per second)
>
> [[Answers|Answers 6]]

More Resources for the Brave and True:
- Designing Data-Intensive Applications: The Big Ideas Behind Reliable,
    Scalable, and Maintainable Systems
    https://www.amazon.com/Designing-Data-Intensive-Applications-Reliable-Maintainable-ebook/dp/B06XPJML5D/
- NoSQL and SQL Data Modeling: Bringing Together Data, Semantics, and Software
    https://www.amazon.com/NoSQL-SQL-Data-Modeling-Semantics/dp/1634621093/

[[<- BACK|Relational Databases]] - [[NEXT ->|Part 1 Conclusion]]
