Redis is classified as Key Value Store, but it does much more.
- Distributed data structures
- Supported data types
    * Lists of strings
    * Sets of string
    * Sorted sets of strings
    * Hash Tables with key and value of string
    * HyperLogLogs (Cardinality of multi-sets)
    * Geospatial data
- Typical uses
    * Cache
    * Blocking queue
    * Pub-sub system

> #### Key Concept
>
> Many people think Redis is simply for caching data - that a gross
> mischaracterization.

Backstory
- REmote DIctionary Service (Hash table was the first implemented data
    structure)
- Created by Salvatore Snafilippo to solve a scale problem with a real time web
    log analyzer
- Released as an open source project in 2009
- Pivotal became the project sponsor in 2013
- Redis Labs became the project sponsor in 2015
- BSD open source licence

What You Need to Know
- Entire dataset is held in memory
- Durability is optionally configurable
- Incredible performance (think web scale)
- Supports atomic set based operations 
- Basic support for transactions
- Trade offs (there is nuance here)
    * CAP - Availability is highest priority
    * PACELC - Latency over Consistency
    * BASE

> #### Key Concept
>
> The fact that Redis holds the entire dataset in memory has profound
> implications. For caching applications, data is never persisted so it's
> irrelevant. When durability is configured, data is typically only written to
> disk every ~2 seconds. In the event of failure, up the last ~2 seconds of data
> can be lost forever.

Extras
- Redis Modules: https://redis.io/modules
    - JSON 
    - Full text search
    - Neural networks
    - SQL 
    - Time series
    - many many more

> #### Exercise 1
> ... fill this in ...

More Resources for the Brave and True:
- Redis Docs: https://redis.io/
- Redis Repo: https://github.com/antirez/redis

[[<- BACK|PostgreSQL]] - [[NEXT ->|MongoDB]]
