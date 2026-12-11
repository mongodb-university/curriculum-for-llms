---
title: Identifying Key Workloads
lesson_number: 2
skill: indexing-design-fundamentals
kind: video_script
word_count: 866
date_updated: 2025-05-09
learning_objectives:
  - Describe the importance of identifying key workloads when developing a good indexing strategy
  - Develop an indexing strategy that creates minimal number of indexes for a given workload
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/indexing-design-fundamentals
  lesson: https://learn.mongodb.com/learn/course/indexing-design-fundamentals/indexing-design-fundamentals/identifying-key-workloads?page=1
---

1. All queries running on a production system should be supported by an index, but indexes come at a cost. We should only create the minimum amount of indexes needed to support our queries.

2. To make sure that we only create the indexes we need, we must understand our key queries and query patterns for critical workloads.

3. In this video, we'll identify and analyze key queries for an example app in order to determine how many indexes we need to create.

4. In our example, we're working on a messaging application that is used by a financial institution, LeafyBank, for secure and seamless communication with their customers.

5. MongoDB stores several collections for this application. For this demo, we'll focus on the messages collection. This collection stores all communications exchanged between the bank and its customers. A typical document in the messages collection looks like this. Currently, this collection doesn't have any indexes, except for the default index on the _id field.

6. In this demonstration, we'll create a few of the indexes necessary to support queries on the messages collection. The queries that we'll focus on are a part of a workload that retrieves and filters messages for a user's inbox.

7. Luckily, we have a framework to guide us through the process.

8. To do this, we need to: Identify and analyze queries for key workloads. Create the minimum number of indexes needed to support those queries and Monitor and maintain those indexes.

9. We'll start by identifying and analyzing queries that retrieve messages for a user's inbox. At this stage, we want to identify common patterns and components shared across queries. With this information, we can create the minimum number of indexes that we need. This step will help us avoid creating redundant indexes.

10. Ideally, identifying and analyzing queries will happen in a pre-production environment. However, as your application evolves, the nature of data access and query patterns may change, requiring adjustments to queries and indexes.

11. To identify if a MongoDB collection needs an index, start by monitoring for slow-performing queries using MongoDB Query Profiler. For more information, check out our skill badge on Monitoring Tools.

12. Let's take a look at the queries that we'll be working with in this demo.

13. The first query is used to retrieve documents from the messages collection for a specific user, identified by userId, where the document timestamps fall within a specified date range. The results are sorted in descending order based on the timestamp. This ensures that the most recent entries in the given date range appear first. This query pattern is commonly used for displaying recent activity or messages for a user within a certain time period.

14. The second query is used to find all messages for a user within a time range and sort those messages by category. This feature helps users quickly find and manage important notifications related to specific categories, such as transactions, loans, or system updates.

15. The final query filters documents by userId and isRead fields. This query is used to track which messages have been read by a user. It can also be used to serve regulatory or compliance purposes by providing an audit trail of message engagement.

16. Now, let's compare the queries to see if we can find any similarities. By identifying similarities between our queries, we can determine the fewest number of indexes that we'll need to support them. Because in many cases, similar queries can be supported by the same index.

17. All three queries filter documents based on the userId field. The first two queries also filter within a particular date range using the timestamp field. The first sorts by timestamp and the second by category. The third query filters using the isRead field in addition to userId.

18. Based on these patterns, we can create only two compound indexes to support all three queries. A compound index supports queries using two or more fields and can reference up to 32 fields. If you're coming from a relational database background, a compound index is similar to a composite index.

19. Like a single field index, the leaf nodes of a compound index store field values and the recordIds that point to relevant documents in the collection. Notice that combined values are sorted first by the first field, or prefix, and then by the second field.

20. Back to our example, we can use one compound index on userId, timestamp, and category to support the first two queries. In addition to this index, we'll also need to create a compound index on userId and isRead for the third query. So we will be able to support all three queries with just two compound indexes.

21. While compound indexes are not the only type of index provided by MongoDB, they are the most commonly used. We'll explore creating the compound indexes for this scenario to learn how to apply best practices.

22. Let's recap what we learned in this video: We introduced you to our example bank messaging app and explained why we need to create indexes on the messages collection.

23. We took the first step in this process by identifying queries that can benefit from an index.

24. Finally, we analyzed the queries to identify similarities. This analysis helped us develop the minimum number of indexes that efficiently support all our query requirements.
