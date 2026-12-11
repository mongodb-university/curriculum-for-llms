---
title: MongoDB's Architecture and Performance
lesson_number: 2
skill: query-optimization
kind: video_script
word_count: 967
date_updated: 2025-02-28
learning_objectives:
  - "Identify 4 architectural components of MongoDB that impact performance: horizontal and vertical scalability, storage engine, document model and query planner"
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/query-optimization
  lesson: https://learn.mongodb.com/learn/course/query-optimization/query-optimization/optimize-query-performance?page=2
---

1. One key to effective query tuning is understanding MongoDB’s architecture. In this video, we'll discuss some aspects of MongoDB’s architecture that are critical for query performance.

2. Specifically, we’ll focus on vertical scalability and horizontal scalability, the storage engine, the document model, and the query planner. By understanding how these components work together to keep things running smoothly, you'll be able to optimize your queries for maximum performance.  Let’s get started!

3. We’ll begin with scalability which is the ability to efficiently handle increasing data and user loads.  When we talk about scalability in MongoDB, we're referring to Vertical Scalability and Horizontal Scalability.

4. Vertical Scalability means adding more resources to a single server—firming up CPU, memory, and storage to meet demand. Horizontal Scalability refers to spreading data across multiple servers. This is the essence of distributing load, handling vast data efficiently, and maintaining performance as the load increases.

5. So, how exactly does MongoDB support scalability? The answer lies in a combination of vertical scaling and sharding, a technique that enables you to distribute the data and workload across multiple nodes.

6. We can choose vertical scaling, sharding, or both. By spreading the load across a cluster of machines, sharding eliminates the limitations imposed by the resources of a single machine. This means MongoDB can manage vast data sets and high request volumes with ease.

7. For instance, imagine a large product catalog. By partitioning it by category or product id, each shard maintains only a portion of the load, leading to smoother operations.

8. Replication is another pillar of MongoDB’s strategy to maintain high availability and scalability by copying data across multiple nodes.

9. This helps distribute read operations across secondary nodes and reduce the load on the primary. However, it's important to understand the consistency trade-offs involved with reading from secondaries. Since secondary nodes may not reflect the most recent writes, these reads can result in stale data. While secondary reads can improve performance, enforcing strict consistency can lead to increased latency due to the time needed to synchronize writes across the nodes.

10. The next aspect of MongoDB's architecture is the storage engine.  WiredTiger is the default storage engine in MongoDB. It uses a variety of techniques, such as compression and caching in memory, to manage data storage and retrieval. This makes it a robust option for workloads that require high throughput and low latency.

11. WiredTiger uses its own caching mechanism alongside the ones provided by the operating system to accelerate data access. This drastically reduces query response times because cached data is pulled from memory.  However, when data is not present in the cache, it must be retrieved from the storage disk, which can increase latency due to the slower nature of disk I/O. While no caching system can perfectly anticipate all data access patterns, WiredTiger is designed to intelligently manage its cache, prioritizing the storage of frequently accessed data. This caching strategy minimizes disk access in most scenarios.

12. Next, let’s talk about the document model.  MongoDB uses a document-oriented data model where data is stored in flexible, JSON-like documents within collections. Each document can have its own unique structure. This feature provides a lot of flexibility but requires strategic data modeling  to optimize query performance.  For a deeper dive into MongoDB document structure, check out our videos on the document model.

13. The last architectural component we’ll discuss is MongoDB’s Query Planner. You can think of the query planner as the brain behind query execution.

14. The query planner is part of a larger query processing architecture that consists of three components: The parser, which interprets, validates, and translates the client's query into an internal format usable by MongoDB.  The next part of MongoDB’s query processing architecture is the query planner, or query optimizer. The query planner selects the most efficient query plan to execute the query and then caches that plan for later use.  The final part is the execution engine, which carries out the chosen query plan and returns the resulting documents to the client.

15. The query planner determines the possible query plans and selects the best one. Query plans are the steps used by the database engine to use a query and return results. Plans can use different indexes, leading to different resource usage levels and time required to run the query. The Query Planner selects and caches the most efficient query plan - that is, the plan that can retrieve the data in the shortest amount of time.

16. When evaluating plans, the query planner takes into account any indexes on the collection.  Indexes support efficient execution of queries in MongoDB. Without indexes, MongoDB must scan every document in a collection to return query results. If an appropriate index exists for a query, MongoDB uses the index to limit the number of documents it must scan.  This can drastically reduce query execution times and improve read performance in MongoDB.

17. For example, let’s say we want to retrieve a list of users who are over the age of 30\. The query planner will assess the possible paths based on the available indexes and then select the approximate optimal path to deliver the results.

18. Great work! In this video, we explored the architectural elements of MongoDB that are essential for optimizing query performance.

19. You learned how MongoDB tackles scalability by using vertical scaling to beef up server resources and horizontal scaling through sharding to distribute data across multiple servers. Then, you learned about the WiredTiger **storage engine** and how it utilizes caching to optimize data retrieval.  We also discussed the **document model**, which organizes data into collections and documents.  Lastly, we examined the **query planner**, our database’s navigator, which selects the most efficient path to execute queries.

20. Understanding the architecture at a high level will be valuable as you learn to optimize your queries.
