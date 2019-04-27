Redis is classified as Key Value Store, but it does much more.

Backstory
- REmote DIctionary Service
- Created by Salvatore Snafilippo to solve a scale problem with a real time web
    log analyzer
- Released as an open source project in 2009
- Pivotal became the project sponsor in 2013
- Redis Labs became the project sponsor in 2015
- BSD open source licence

What You Need to Know
- In memory, durability is optional
    * The way data is persisted is configurable
    * Data written to disk every ~2 sec
- Incredible performance
- Trades speed for durability
- Store complex data (not as robust as a document store)
    * Lists of strings
    * Sets of string
    * Sorted sets of strings
    * Hash Tables with key and value of string
    * HyperLogLogs
    * Stream
    * Geospatial data
    * JSON with plugin
- Supports atomic set based operations 
- Can be used as a simple hash table, blocking queue, or pub-sub system
- Basic support for transactions

Many people think Redis is simply for caching data - that a gross
mischaracterization.

Complex data types
- hashes
- sets
- sorted sets
- lists

Collections can store 2^32 elements per key



Increased risk of data loss in the event of a hardware failure

Typical use case is caching

> #### Exercise 1
> ... fill this in ...

More Resources for the Brave and True:
- Redis Docs: https://redis.io/
- Redis Repo: https://github.com/antirez/redis

[[<- BACK|PostgreSQL]] - [[NEXT ->|MongoDB]]
