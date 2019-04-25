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


More Resources for the Brave and True:
- Theory and Practice of Relational Algebra: Transforming Relational Algebra to
    SQL
    https://www.amazon.com/Theory-Practice-Relational-Algebra-Transforming/dp/3847326848/ref=sr_1_3

[[<- BACK|Indexes]] - [[NEXT ->|NoSQL Databases]]
