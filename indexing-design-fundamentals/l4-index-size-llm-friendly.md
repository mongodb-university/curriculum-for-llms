---
title: Index Size
lesson_number: 4
skill: indexing-design-fundamentals
kind: video_script
word_count: 761
date_updated: 2025-05-09
learning_objectives:
  - Create an optimized compound index where two fields perform equality matches
  - Describe how index prefix compression impacts the size of the index
  - Use a partial indexes to index documents in a collection that meet a specified filter expression
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/indexing-design-fundamentals
  lesson: https://learn.mongodb.com/learn/course/indexing-design-fundamentals/indexing-design-fundamentals/index-size?page=1
---

1. By now you understand that the order of your index keys determines if the index will support a query and how efficient it is at finding relevant documents. You also know that we can use the ESR guideline to help determine the order of fields.

2. But what happens if we have two or more fields performing an equality match in a query…does it matter which comes first?

3. We could be tempted to say that it doesn't because the order won't make the queries any faster or slower. But it will affect the size of your index. In this video, we'll discuss how an index prefix and prefix compression can affect the size of an index. We'll also show you how partial indexes can help with resource utilization. Then we'll apply what we learn to our bank messaging app.

4. Let's briefly recall where we are in the process of creating indexes for our bank messaging app.

5. To support these three queries we need to create two indexes. All three queries are used to retrieve and filter messages for a user's inbox. So far we've designed one compound index to support the first two queries, now we need to design a second compound index to support the third query.

6. Query 3 displays all unread messages for one user in their inbox. It helps us query for messages that haven't been seen by customers in order to comply with regulations on bank notifications.

7. This query uses an equality match on userId and isRead. We need to create a compound index on userID and isRead, but the query performs an equality match on both fields.

8. No matter which order we choose, both options will index the same number of documents. The B+-tree for each option will have the same depth, which means that performance for both indexes will be the same. So, why does the order matter?

9. The order of the equality match fields in the index won't affect query execution times, but it can affect the size of the index. This is because of MongoDB's index format, which uses prefix compression.

10. MongoDB uses prefix compression to store index keys more efficiently by storing identical prefixes only once per page. So, the more identical prefixes that we have, the fewer we have to store! This means that if the index prefix includes a field with a low number of distinct values, otherwise known as a low-cardinality field, then the index will actually be smaller.

11. A smaller index means more efficient resource usage, so we want to take advantage of prefix compression whenever possible.

12. Let's take a look at how this applies to the fields that we need to index for the third query. userId is an example of high cardinality because each user has a unique ID. isRead, on the other hand, is low cardinality, because it is a boolean and only has two possible values: true or false.

13. In this case, using isRead as the first field will make our index much smaller, because it is a low-cardinality field.

14. This is great but there is actually one more thing that we can do to make this index even smaller.

15. In our case, we're only ever querying on isRead: false to find unread messages. This means that we really only care about this sliver of values on the left side of our index.

16. Rather than indexing all documents in the messages collection, we can use a partial index to only index documents where isRead is false.

17. Partial indexes only index documents in a collection that meet a specified filter expression. They have lower storage requirements and can reduce the performance costs for index creation and maintenance.

18. By adding a partial filter expression when we create the index for this query, only documents where isRead is false will be included in the index. This will drastically reduce the size of the index over time!

19. Nice work! We've decided on indexes for all three of our queries, now we need to create them! First, let's recap what we covered in this video: A smaller index means more efficient resource usage, so we want to keep our indexes as small as possible.

20. MongoDB uses index prefix compression to reduce the size of an index. When our query patterns allow and we have more than one equality match, use a low-cardinality field as the index prefix to further reduce the size of an index.

21. Partial indexes only index documents in a collection that meet a specified filter expression. Use a partial index whenever possible to further reduce the size of an index.
