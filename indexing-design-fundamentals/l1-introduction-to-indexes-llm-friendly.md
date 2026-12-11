---
title: Introduction to Indexes
lesson_number: 1
skill: indexing-design-fundamentals
kind: video_script
word_count: 1000
date_updated: 2025-05-09
learning_objectives:
  - Define indexes
  - Identify different types of indexes
  - Identify the benefits of using indexes
  - Identify the costs of using indexes
  - Identify how to create indexes
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/indexing-design-fundamentals
  lesson: https://learn.mongodb.com/learn/course/indexing-design-fundamentals/indexing-design-fundamentals/introduction-to-indexes
---

1. Indexes are an essential part of query optimization in MongoDB. But to understand why and how they fit into a strategy, we need to understand how they work.

2. In this video we'll discuss what an index is, why they are so efficient for finding and retrieving documents, and briefly discuss some of the types of indexes that are available.

3. Let's start by defining an index. Indexes are special data structures that store a small portion of the collection's data in an ordered format. This format is optimized for fast search. But why should you use indexes?

4. Consider an orders collection without any indexes. If we want to find a document that contains a specific order_id, MongoDB has to search every document in the collection to find it. This is known as a collection scan.

5. Why is this a problem? Well, searching every document in a collection is time consuming! Performing a collection scan will slow down read operations and negatively impact performance.

6. If we add an index on the order_id field, we can use the index to efficiently retrieve the documents we need, instead of scanning the entire collection.

7. Let's take a look at how indexes do this.

8. When a B+ tree is used to build an index, it consists of internal nodes that contain keys that help the database quickly traverse the index, and leaf nodes that are the endpoint of the structure.

9. When an index is selected for a query, the database traverses the index, starting at the root of the tree, then follows the pointers in the internal nodes down to the leaf nodes.

10. The leaf nodes of the B+ tree contain keys that represent the indexed field value and recordIds for the actual document or documents that contain that value. You can think of this recordId as a shortcut to where the document is stored. Once you find the leaf node you can access the document. In this example, the leaf node will include the value 3 and recordID that points to the corresponding document. So, instead of reading all of the documents in the collection to find a document with order_id: 3, the index points the query towards the one document it is searching for.

11. This is an example of a simple equality match, but indexes can help optimize range and sort operations too.

12. Say we are querying for order_ids that are less than 4. The index allows us to quickly collect recordIds from leaf nodes, starting from one until we reach the value of four. Additionally, the recordIds will be sorted, in this case in ascending order.

13. Or, say we have a query that sorts all order_ids in ascending order. Without an index, this sort would happen in memory. With an index on the order_id field, data is stored in order, so MongoDB can retrieve the documents by scanning the index either in forward or reverse order, supporting both ascending or descending sort requests.

14. Speaking of memory, in addition to being much faster, indexes can also help with resource usage.

15. Memory is a precious resource, so we want to use it as efficiently as possible. When MongoDB performs a collection scan, every document from the orders collection is pulled into memory. As the collection grows, this negatively impacts system performance.

16. With an index, we only need to pull the relevant section of the index and the document that matches our query into memory. That's a much more efficient use of our resources!

17. The example that we've been following so far is of a single field index on the order_id field, but MongoDB offers other index types and properties to support different types of data and queries.

18. The most common indexes are single-field indexes, which index on values for one field, and compound indexes, which index on two or more fields.

19. Other types of indexes include multikey indexes. Geospatial indexes. Text indexes. Hashed indexes. And, wildcard indexes.

20. MongoDB also provides other index types that can be created by adjusting the options for an index. For example, a partial index only includes documents from a collection that meet a specific filter criteria. And we set that criteria by adding a partialFilterExpression when we create the index. Check out the MongoDB documentation for more information on each type of index.

21. But how do we create an index? The Atlas Data explorer, Atlas CLI, MongoDB Shell, and the MongoDB drivers all use the createIndex command when building an index.

22. But before you start creating indexes for all of your queries, it's important to be aware of the associated cost.

23. First, while indexes improve the performance of read operations they come at the cost of write operations. Whenever a document is inserted, updated, or deleted, the database must atomically update corresponding index entries, adding time to write operations. Indexes also consume additional disk space and memory, which can be considerable depending on the number and sizes of indexes.

24. To mitigate these costs, we can use the following framework to manage the lifecycle of our indexes: Identify queries for key workloads that can benefit from an index. Create the minimum number of indexes that support those workloads and Monitor and maintain indexes.

25. We'll show you how to apply this framework along with best practices by walking you through a real-world scenario involving a messaging application used by a bank to send secure messages to customers.

26. For now, let's quickly recap what we covered in this lesson: Indexes are special data structures that store a small portion of a collection's data in an ordered format that is optimized for fast search.

27. Indexes are crucial for optimizing query performance in MongoDB because they allow the database to quickly locate and retrieve documents, eliminating the need to scan entire collections.

28. While indexes enhance read performance significantly, they also introduce overhead for write operations and can consume additional resources.

29. To manage indexes effectively, identify key workloads that can benefit from indexing, create only necessary indexes to support these workloads, and regularly monitor and adjust the indexing strategy to align with your needs.
