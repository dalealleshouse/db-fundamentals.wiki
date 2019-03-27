#### Answers Quiz 1

Identify the appropriate CAP quality attribute (consistency, availability, or
partition tolerance) to forgo for each use case:
1. Financial transactions
1. Social media applications
1. Content management
1. Online sales inventory
1. The app you're currently working

> **Financial transactions** - Availability, making financial decisions based on
> stale data could result in financial harm.
>
> **Social media applications** - Consistency, there is very little harm that
> can come from stale social media content
>
> **Content management** - Consistency, it is better to serve stale content than
> serve immediately than force users to wait for a partition to recover
>
> **Online sales inventory** - Availability, selling the same item twice cause
> some significant customer dissatisfaction. However, this could be a bit of a
> judgement call...
>
> **The app you're currently working** - Hey, I can't give you all the
> answers...


[[Go Back|CAP Theorem#quiz-1]]
