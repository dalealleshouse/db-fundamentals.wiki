# Answers Quiz 4

1. Why do databases have a restriction of a single clustered index per table?
> It's impossible to have more than one clustered index because they change the
> order in which the actual table data is stored. Who thought up this ridiculous
> question?

2. What is the theoretical limit to the number of indexes that can be placed on
   a table.
> Because indexes are stored separately from table data, there is no theoretical
> limit. The biggest concern is the fact that insert/update operations get
> slower as more indexes are added.

[[Go Back|Indexes#quiz-4]]
