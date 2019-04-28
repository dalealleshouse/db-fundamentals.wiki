MongoDB is a Document Database

Backstory
- Mongo is derived from huMONGOus because it is designed for ultimate
    scalability
- 10gen was a platform as a service startup incepted in 2007
- 10gen created MongoDB due to a lack of open source web scale databases
- 10gen decided to scrap the platform and focus on MongoDB in 2009
- 10gen changed it's name to MongoDB in 2013
- Server Side Public License (SSPL)

What You Need to Know
- Horizontal scale is easy
    * Creating a partition tolerant system is trivial; however, trade-offs are
        involved
    * By default, all reads and writes go to the master and replicas are only
        for failover
    * Enabling reading from replicas transforms the system to be eventually
        consistent
- Trade-offs
    * CAP - Configurable
    * PACELC - Configurable
    * BASE

Extras

> #### Exercise 3
> ... fill this in ...

More Resources for the Brave and True:
- MongoDB Docs: https://www.mongodb.com/
- MongoDB Repo: https://github.com/mongodb/mongo

[[<- BACK|Redis]] - [[NEXT ->|NoSQL on PostgreSQL]]
