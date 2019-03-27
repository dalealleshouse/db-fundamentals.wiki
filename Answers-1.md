# Answers Quiz 1

Identify the appropriate CAP quality attribute (consistency, availability, or
partition tolerance) to forgo for each use case:
1. Financial transactions
> Availability, making financial decisions based on stale data could result in
> financial harm.
2. Social media applications
> Consistency, there is very little harm that can come from stale social media
> content
3. Content management
> Consistency, it is better to serve stale content than serve immediately than
> force users to wait for a partition to recover
4. Online sales inventory
> Availability, selling the same item twice could result in significant customer
> dissatisfaction. However, this could be a bit of a judgement call...
5. The app you're currently working on
> Hey, I can't give you all the answers...


[[Go Back|CAP Theorem#quiz-1]]
