# CAP Theorem (AKA Brewer's Theorem)

CAVEAT EMPTOR:
- CAP applies to any distributed system; however, it is commonly relegated to
    database systems.
- In the interest of time and utility, minutia is neglected. Please read the
    original papers listed in the bibliography for a full treatment of the
    material.

Origins
- Conceived in 1998 by Eric Brewer of Berkeley as a response to burgeoning "web
    scale" problem.
- Formal proof published (rendering it a theorem) in 2002 by Seth Gilbert and
    Nancy Lynch of MIT

Stated Succinctly: A Database can only have two out of three CAP quality
attributes, so choose wisely...

![CAP Theorem](CAP-Theorem.png)

Consistency (Gilbert and Lynch use the work "atomic" as a synonym)
- All nodes share exactly the same data at all times
- Read operations will always return the value of the last write operation
- Transactions start and end in a consistent state

Availability
- Every request receives an immediate response

Partition Tolerance
- Assuming data is distributed across many nodes; a "partition" is an event that
    renders any node in the system unavailable. Tolerance is a system's ability
    to continue to operate when a partition occurs.
- "No set of failures less than total network failure is allowed to cause the
    system to respond incorrectly" (Gilbert and Lynch)

CAP generally becomes a concern when an application scales.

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

WARNING: This is just an abstraction!

![Magritte Pipe](MagrittePipe.jpg)
- In reality, the CAP quality attributes aren't a binary proposition
- More like dials than light switches

> #### KEY CONCEPT:
>
> The CAP Theorem succinctly describes the engineering trade offs to consider
> when designing a distributed system. There is no "ideal configuration". 

> #### Quiz 1
>
> Identify the appropriate CAP quality attribute (consistency, availability, or
> partition tolerance) to forgo for each use case:
> 1. Financial transactions
> 1. Social media applications
> 1. Content management
> 1. Online sales inventory
> 1. The app you're currently working
>
> [[Answers 1]]

Bonus Content:

Dissenting Opinion - 
http://guysblogspot.blogspot.com/2008/09/cap-solution-proving-brewer-wrong.html
- Dale's analysis - the "disconnect" is a failure to clearly define terms and a
    misunderstanding of the abstract concept.
