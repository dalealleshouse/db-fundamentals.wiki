The previous two sections have  b



ACID: Atomicity, Consistency, Isolation (consumers will never see intermediate
state from another consumer), and Durability
* C and I can be traded for availability, graceful degradation, and performance
- Strong consistency
- Isolation
- Focus on commit
- Nested transactions
- Availability?
- Conservative (pessimistic)
- Difficult evolution (eg schema)

BASE: Basically Available Soft-state Eventual consistency
- Weak consistency (stale data OK)
- Availability first
- Best effort
- Approximate answers OK
- Aggressive (optimistic)
- Simpler!
- Faster
- Easier evolution

