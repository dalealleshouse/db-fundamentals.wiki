This section is particularly laconic because it's assumed that most participants
have worked with a relational database before.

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

> #### Key Concept
>
> This following trade-offs/advantages/shortcomings are *generalizations*, this
> may not be true of all systems.

Trade-offs:
- CAP - Consistency is always prioritized and partition tolerance is rarely an
    option
- PACELC - Consistency over Latency
- ACID

Advantages:
- Mature tooling 
- Ubiquity
- Flexible query language (SQL)

Shortcomings:
- Single point of failure
- Impedance Mismatch
    * data in tables and rows, applications *NEVER* consume data this way.
    * Typically overcome via an ORM (painful)

More Resources for the Brave and True:
- Theory and Practice of Relational Algebra: Transforming Relational Algebra to
    SQL
    https://www.amazon.com/Theory-Practice-Relational-Algebra-Transforming/dp/3847326848/ref=sr_1_3

[[<- BACK|ACID vs BASE]] - [[NEXT ->|NoSQL Databases]]
