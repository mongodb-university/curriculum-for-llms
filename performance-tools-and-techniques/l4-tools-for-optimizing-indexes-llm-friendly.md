---
title: Tools for Optimizing Indexes
lesson_number: 4
skill: performance-tools-and-techniques
kind: video_script
word_count: 1133
date_updated: 2025-06-05
learning_objectives:
  - Understand the fundamental role of indexes in query performance.
  - Identify the types of queries used by our application and design effective indexes.
  - Learn to use the Atlas Performance Advisor for recommendations on index optimization.
  - Evaluate the Atlas Performance Advisor's suggestions and their rationale.
  - Implement recommended indexes and monitor their impact on query performance.
  - Use profiling and monitoring tools to assess the effectiveness of index changes.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/performance-tools-and-techniques
  lesson: https://learn.mongodb.com/learn/course/performance-tools-and-techniques/performance-tools-and-techniques/tools-for-optimizing-indexes
---

1. Since most performance problems are due to index bottlenecks, mastering their identification and resolution is essential for optimal performance. In this lesson, we’ll learn how to optimize indexes in a MongoDB database. By the end of this lesson, you’ll know how to leverage MongoDB tools like the Atlas Performance Advisor and the MongoDB shell to fine-tune indexes and monitor performance improvements. Let’s dive in.

2. Indexes serve as a navigation tool for your database, enabling quick query execution without scanning entire collections.

3. However, without proper indexes, your database resorts to full collection scans, which consume memory, CPU, and disk I/O. This slow down feeds back to your application.

4. Optimizing indexes has a direct impact on database efficiency, scalability, and responsiveness. Refining index configurations will support and maintain application performance

5. This ensures our system remains prepared to handle growing workloads without sacrificing performance. Let’s walk through the practical steps to achieve this from an operational perspective.

6. If we're running an M10 or higher Atlas cluster, we can use the MongoDB Atlas Performance Advisor to monitor and analyze queries executed in our database and get actionable recommendations to improve query performance.

7. Some of its key features include: Index Suggestions to enhance data retrieval speed. Slow Query Identification  Identifying unused indexes to find those that are consuming resources  Schema recommendations for data modeling changes  And finally, Query modifier suggestions to advise on how to refactor queries for better performance.

8. To access Performance Advisor, we need to be logged into our MongoDB Atlas account.

9. We select our cluster and then click here to go to the overview page.  From here we click the Performance Advisor tab.  This takes us to the Optimize performance page of the Advisor.

10. This is where the Performance Advisor provides suggestions for optimizing queries. These recommendations are based on analysis of our cluster's query patterns.

11. In this case, we  see that the performance advisor doesn’t have any Schema recommendations but does recommend adding indexes to our cluster. This number tells us how many index recommendations it suggests. By clicking here, we can look at the specifics.

12. On the create indexes  page, the suggestions are listed in the order of impact. Each suggestion provides the namespace for the recommendation, the suggested index structure, and metadata about the anticipated impact.  Below this, we see which indexes currently exist, and the queries that will be directly improved by adding that particular index. By viewing the sample queries for each index, we can decide which of the index suggestions we want to create, if any.

13. Looking at a sample query, we can see the query matches on the address.market and amenities fields, and contains range queries on the price, minimum nights, and bedrooms fields.

14. From the suggested index metadata, we also know that the queries scanned a lot of documents to get the result set. Let’s create this index and evaluate the improvements.

15. The Performance Advisor makes it easy to add a recommended index to our collection.

16. It just takes the click of a button - the create index button here. This brings up a popup with the index information. By clicking the review button, we confirm that we want to build the index. When the screen clears, we can see that no index suggestions exist, letting us know our index has been built. Depending on the size of the dataset, this may take a few seconds or several minutes.

17. Now that we’ve created the index, we can test and evaluate the query with explain.

18. Let’s run the query in the MongoDB shell.  Wow! The query is now below the 100 millisecond threshold. What an improvement.

19. We can see that the query is performing an index scan using the index we just created, and the execution time is just a few milliseconds. Nice!

20. If we're not running on Atlas, we can also create or modify indexes in the MongoDB shell by using the createIndex() or createIndexes() methods.  For example, to create an index on the email field, use this command, where 1 specifies ascending order. For compound indexes across multiple fields, you can specify them in order.  To inspect existing indexes, use .getIndexes(). If we plan to remove an unused index, we can test the effects by hiding it first. If the testing is positive, we can remove the index by running the dropIndex command.  For more information on working with indexes in the MongoDB shell, check out our indexing content.

21. Even though we've used the Performance advisor and the MongoDB shell to optimize query performance, we can't just walk away from the situation. We need to have a plan for continuous monitoring and optimisation of our MongoDB database that adapts as our application grows.

22. Operational workloads evolve over time as user traffic, application features, and data grow. Periodic review of indexing strategies ensures our database remains optimized. A query pattern that worked yesterday may no longer apply if the workload has shifted significantly.

23. To effectively monitor for these shifts and identify where new indexing strategies might be needed, regular profiling is key.

24. Consider broader trends such as increasing data volume or peak traffic periods. These changes may call for a more nuanced indexing approach than currently exists. We may need compound indexes for multi-field queries or unique indexes to enforce data constraints. We should always factor in system scalability as part of our strategy.

25. To gain these deeper insights, we should consider having the database profiler enabled to capture operations that exceed our defined threshold.  This allows us to track slow-running queries, providing detailed data on execution times, query patterns, and resource usage.

26. We can use this data to determine whether recently added indexes are effectively reducing latency and resource consumption.

27. Furthermore, MongoDB Atlas offers the Real-Time Monitoring panel for real-time feedback. As we make adjustments, we can review key metrics like query execution times, memory utilization, and I/O activity.

28. This real-time visibility ensures your changes are delivering the desired results and helps you quickly identify if new bottlenecks arise.

29. Keep revisiting tools like the Atlas Performance Advisor and the database profiler whenever database performance metrics change or new bottlenecks arise. Iterative improvements are key to maintaining peak operational efficiency as workloads fluctuate.

30. Great Job! In this lesson, we learned about the tools for optimizing indexes in our MongoDB instance.  First, we explored how indexes serve as crucial navigation tools for our database, drastically speeding up queries by avoiding full collection scans.  Then, we dove into the practical steps for optimizing existing indexes and creating new ones with  MongoDB Atlas's Performance Advisor and the MongoDB shell.    Finally, we emphasized that index optimization is a continuous process, highlighting the importance of ongoing profiling and monitoring to ensure our database stays efficient as workloads evolve.
