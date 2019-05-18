## Ubiquitous Language
- High Availability (HA): The ability of a system to remain operational over a
    long length of time. Typically implies redundancies that allow the system to
    continue to operate in the event of a failure of any of its constituent
    components.
- Network Partition: Failure condition that results in an inability of nodes to
    communicate.

## CAP Theorem (AKA Brewer's Theorem)
Origins
- Conceived in 1998 by Eric Brewer of Berkeley as a response to burgeoning "web
    scale" problem.
- Formal proof published (rendering it a theorem) in 2002 by Seth Gilbert and
    Nancy Lynch of MIT

Possibly one of the most misunderstood theorems in software engineering.
- Reading 10 random sources on the internet, it was obvious that none of them
    had read the original paper.

Stated Succinctly: In the event of a network partition, distributed systems can
only have two out of three CAP attributes, so choose wisely...
- *Distributed* is a key word here, CAP does not apply to single node systems
    because they are not partition tolerant

![CAP Theorem](CAP-Theorem.png)

> #### Aside
>
> It is a common held misconception that CAP imposes constraints on the system
> during normal operation. This is blatantly false. The limitations are ONLY
> valid in the event of a network/hardware failure.

Consistency (Gilbert and Lynch use the work "atomic" as a synonym)
- Naively stated, all nodes share the same data at all times
- Specifically, linearizability or sequential consistency

Availability
- Naively stated, every request receives a response
- All non-failed nodes on any side of a network partition respond to requests.
- CAP makes no comment on latency; however, in the event that it causes of a
    timeout, latency equates to unavailability

Partition Tolerance
- A system's ability to continue to operate when a network partition occurs.
- "No set of failures less than total network failure is allowed to cause the
    system to respond incorrectly" (Gilbert and Lynch)

What happens when you forgo...
- Consistency
    * Adopt an "eventually consistent" (AKA highly available) model in which
        each read will return an automatic result that may be out of sync with
        other nodes.
    * It is assumed that data will "eventually" sync.
    * Examples: DNS, NoSQL (generally)

    ![Forgo Consistency](forgo-consistency.png)
- Availability
    * Delay responding (become unavailable) until all data becomes consistent. 
    * Caveat: Availability is usually a problem when you need it most (high load
        times)
    * Examples: Relational DBMS (generally)

    ![Forgo Availability](forgo-availability.png)
- Partition Tolerance
    * Any network/hardware failure will result in complete and total system
        collapse
    * Examples: Single site database, LDAP

    ![Forgo Partition Tolerance](forgo-partition-tolerance.png)

> #### Group Exercise
>
> 3 volunteers act as database node that maintain a shared counter and respond
> to queries from the facilitator.
>
> Arrange the database nodes in the following partition tolerant configurations:
> 1. Consistency prioritized - Single master node (read/write), two slave nodes
>    (read only)
> 1. Consistency prioritized - Three read/write nodes
> 1. Availability prioritized - Single master node (read/write), two slave nodes
>    (read only) 
> 1. Availability prioritized - Three read/write nodes

WARNING: This is just an abstraction!

![Magritte Pipe](MagrittePipe.jpg)
- In reality, the CAP attributes aren't a binary proposition
- More like dials than light switches
- "The modern CAP goal should be to maximize combinations of consistency and
    availability that make sense for the specific application." - Eric Brewer

## Understand Your Requirements
This first questions when choosing a database solution:

- Is a single point of failure an acceptable risk?
- In the event of a failure (rare condition) what is most important, consistency
    or availability?

> #### KEY CONCEPT
>
> The CAP Theorem succinctly describes the engineering trade offs to consider
> when designing a distributed system. There is no "ideal configuration". 

> #### Quiz 1
>
> Assuming partition tolerance is a requirement, identify the appropriate CAP
> attribute (consistency or availability) to forgo for each use case:
> 1. Financial transactions
> 1. Social media applications
> 1. Content management
> 1. Online sales inventory
> 1. The app you're currently working on
>
> [[Answers|Answers 1]]

[[<- BACK|Theory]] - [[NEXT ->|PACELC Theorem]]
