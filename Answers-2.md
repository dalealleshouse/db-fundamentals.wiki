# Answers Quiz 2

For the following two questions, consider a distributed system that maintains a
catalog of books. The system has one million users worldwide and has data
replicated across 100 database nodes.

1. For this question, assume the system designers have chosen to prioritize
   response times over consistency. What are the possible results for the
   following sequence of actions.
  - User adds a book to the catalog from the "add book" page
  - User immediately navigates to the catalog page to find the added book
> The user could immediately see the added book in the catalog if the request
> node has already processed the update. On the other hand, the user may not be
> unable to find it initially.
>
> Had the system designers chosen consistency, the page may have seemed
> unresponsive, but the book would definitely be available immediately.

2. For this question, assume the system designers have chosen to prioritize
   consistency over response time. What is the possible result of the following
   sequence of events.
  - User A, located in the US, decides to do a mass update on books written by
    the venerable poet Flying Monkey Itch.
  - Microseconds later, User B, located in Australia, decides to display all
    books by the same poetic genius.
> User B will most likely perceive the system as unresponsive. This may not be a
> bad thing. Perhaps they will have time to deeply consider their life choices
> and embrace better poetry.
>
> User B would be unaffected by User A's update had the designers chosen to
> prioritize response time over consistency.

[[Go Back|PACELC Theorem#quiz-2]]
