## Ubiquitous Language
- Performance: amount of time required to complete a single request.
- Throughput: the number of transactions that can be completed in a period of
    time.

> Aside:
>
> Although it is not intuitive, in a distributed system improved performance
> does not equate to improved throughput. In fact, they are often inversely
> related.

## Understand Your Requirements
CAP models the unavoidable real-world limitations associated with building a
highly available system. Another important requirement is throughput/latency
characteristics.

- What are the throughput requirements?
- What is a tolerable amount of latency?

> Aside:
>
> Unless you are measuring throughput in hundreds of requests per second or
> performance in terms of microseconds, this isn't that important...

The PACELC theorem imposes hard limits on latency.

## PACELC Theorem
Extension of the CAP Theorem

Origin
- Conceived in 2012 by Daniel J. Abadi of Yale (Please read this GREAT article
    linked in the bibliography)

<pre>
    <b>P</b>artitioning
    <b>A</b>vailability
    <b>C</b>onsistency
    <b>E</b>lse
    <b>L</b>atency
    <b>C</b>onsistency
</pre>

CAP theorem applies exclusively to partition events, PACELC models the hard
constraints inherit in data redundancy during normal operation.
- Even through partitions are unavoidable, they are fairly rare

Stated Succinctly: In the absence of a partition, the choice must be made
between latency and consistency.
- CAP's trade-offs are a result of failures
- PACELC's trade-offs are the result of the *possibility* of failure

![PACELC](pacelc.png)

> KEY CONCEPT:
>
> From here forward, assume we are discussing systems under normal operating
> conditions

It's unfortunate that CAP was devised before PACELC because there are naming
collisions.
- Latency and Availability are often conflated
    * For our purposes
        - A request is latent when it is delayed yet does not result in a
            timeout
        - A request is unavailable when latency leads to a timeout
    * Make sure you understand how author's define latency/availability because
        they are often conflated
- PACELC consistency's definition is consistent (pun partially intended) with
    CAP's

Assumption: Highly available systems must replicate data across a network
- Replicating data takes time, which equates to latency
- Avoiding much minutia, there are two options:
    * On every request, block all other reads and writes until data is
        consistent across all nodes
    * Requisite for transaction support
    * Significant complexity involved

    ![PACELC Consistency](pacelc-consistency.png)
    * Serve request with available data, which could be stale, trust data will
        be become eventually consistent.
    * Simple

    ![PACELC Latency](pacelc-latency.png)

Reality Check
- If all replicas reside in a single data center, the trade offs are negligible
- Consistency delays in a properly provisioned and configured system are
    typically measured in milliseconds (the key phrase here being "properly
    provisioned and configured").
- Similar to CAP, these are not binary constructs. There are many methods for
    tuning each quality attribute.

> #### KEY CONCEPT
>
> Distributed systems must make trade offs between latency and consistency under
> normal operating conditions. These trade offs are a result of the need to
> replicate data in the event of a *possible* failure.

> #### Quiz 2
>
> For the following two questions, consider a distributed system that maintains
> a catalog of books. The system has one million users worldwide and has data
> replicated across 100 database nodes.
>
> 1. For this question, assume the system designers have chosen to prioritize
>    response times over consistency. What are the possible results for the
>    following sequence of actions.
>   - User adds a book to the catalog from the "add book" page
>   - User immediately navigates to the catalog page to find the added book
>
> 2. For this question, assume the system designers have chosen to prioritize
>    consistency over response time. What is the possible result of the
>    following sequence of events.
>   - User A, located in the US, decides to do a mass update on books written by
>     the venerable poet Flying Monkey Itch.
>   - Microseconds later, User B, located in Australia, decides to display all
>     books by the same poetic genius.
>
> [[Answers|Answers 2]]

[[<- BACK|CAP Theorem]] - [[NEXT ->|ACID vs BASE]]
