---
title: Strategies and Tools for Tuning MongoDB Queries
lesson_number: 3
skill: query-optimization
kind: video_script
word_count: 1080
date_updated: 2025-02-28
learning_objectives:
  - "Describe the query tuning lifecycle: identify, analyze, and optimize"
  - "Identify tools you can use to identify slow queries: log files, query profiler, database profiler"
  - Use the explain() plan to analyze slow queries
  - Describe options for optimizing slow queries, creating, modifying, or forcing the use of indexes, altering queries, or adjusting the data model
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/query-optimization
  lesson: https://learn.mongodb.com/learn/course/query-optimization/query-optimization/optimize-query-performance?page=3
---

1. If you're trying to fix something, it's important to have the right tools for the job. But having the right tools means nothing if you don't know how to use them.   In this video, we’ll cover some strategies and tools to fix underperforming queries.

2. Let's begin with a quick recap of the query tuning lifecycle. The three phases are: Identify Analyze and optimize. The Identify phase is where we start pinpointing problem areas. In the Analyze phase, we examine the problematic queries. And the Optimize phase is where we make changes

3. In the Identify phase, to  look for slow queries, we use tools such as:  ll the log files, the Query Profiler in Atlas and Database Profiler in the MongoDB shell.

4. The simplest way to find slow queries  is to use command line tools. For instance, you can use the grep command to find log entries that contain "Slow query" in them.

5. This is because MongoDB logs queries that exceed a certain execution time. This is known as the "slowms" threshold. By default, this threshold is set to 100 milliseconds, but we can change that threshold based on our business requirements.

6. Once a query exceeds the slowms threshold, MongoDB logs important details about it, such as the specific query being executed, the execution time, any indexes used,  the number of documents examined versus returned, and other information. This info is  crucial for figuring out why a query or a query pattern might be underperforming and the best strategy for fixing it.

7. \>We can also profile our queries to find ones that are performing poorly. MongoDB provides various tools such as Query Profiler in Atlas and Database Profiler in MongoDB shell. Like the log file, these tools capture valuable details about query performance that can identify problematic queries

8. The Query Profiler, also available in Atlas M10 or higher clusters, captures metrics such as execution time, number of documents examined, and the number of documents-examined-to-returned  ratio for each operation.

9. It also offers other  granular insights and supports historical analysis, helping to identify performance bottlenecks and track the impact of optimizations over time.  Atlas displays this data on the Query Profiler tab in the Query Insights section of your Atlas dashboard.

10. If you're not using Atlas, you can use the Database Profiler.  It is accessible from the MongoDB shell and  collects information about database commands executed against a running mongod instance.

11. The Database Profiler records similar metrics as the log files, making it a good alternative if the logs are not  easily accessible from your machine. We can configure the profiler's logging level and its data is stored in the system.profile collection, making it easy to query and analyze the data directly from the shell.

12. The next phase is the Analyze phase. To analyze poorly performing queries, we can use explain plans.

13. Explain plans are a fantastic resource that give insight into how MongoDB executes a query,  the execution path, and any indexes used. By analyzing the output of the explain() function, we can understand the efficiency of our queries. The output  includes which indexes were used, the number of documents that were scanned, and whether the query was covered by an index or not.

14. Once we've analyzed our poorly performing queries, we can proceed to the Optimize phase. We can accomplish this in a variety of ways: Adding or modifying indexes on our collections Forcing the use of specific indexes for a query shape Altering our queries, and Altering our data model

15. To achieve this, we can leverage a number of MongoDB tools such as the Performance Advisor in Atlas, as well as the createIndex command and Query settings available in the MongoDB shell.

16. Adding or modifying indexes in Atlas M10 or higher clusters is made easier by the Performance Advisor tool

17. It identifies slow-running queries and provides recommendations for enhancing query efficiency, such as adding or dropping indexes.

18. If we're not using Atlas, we can still add indexes to our collections from the MongoDB shell.

19. We can create indexes for a collection by using the createIndex command.  We pass in the field names that we’ll include in the index, followed by either a 1 for ascending, or minus 1 for descending. These values determine the order that fields are stored in the index. Either sorting order can be used for both ascending or descending sorts. But if we're using compound indexes to optimize a query, it's best to sort the fields in the manner that you plan to sort in your queries.

20. If indexes are not being used properly to optimize query performance, we can force the use of specific indexes on the server without having to alter our codebase.   We can do this by utilizing query settings to optimize the query execution.

21. Query settings allow us to include index hints for specific query shapes. These settings persist across cluster shutdowns and are used by the query planner during plan selection.

22. If these attempts at optimization still result in poor performance, we may need to look at altering our queries to better align with our schema or alter our data model itself.   Though this approach is intensive, it aligns data modeling with query patterns and improves efficiency.

23. Well, we just talked about a lot of different strategies and tools, and you’re probably wondering how to apply them all. Don't worry, we’ll dive deeper into these tools later.

24. Let’s recap what you learned.  First, we explored the query tuning lifecycle, which involves three phases: Identify, Analyze, and Optimize.  .

25. In the Identify phase, we use strategies like scanning log files for slow queries and profiling queries with MongoDB tools such as the Query Profiler in Atlas and the Database Profiler in the MongoDB shell.

26. During the Analyze phase, we learned that we can utilize explain plans to gain insights into query execution paths, including index usage and document scan counts. This analysis helps us understand query efficiency.

27. In the Optimize phase, we enhance query performance by adding or modifying indexes, forcing specific index usage, altering queries, or modifying the data model.  The Performance Advisor in Atlas can automate some of these optimizations by suggesting index improvements for slow queries. If not using Atlas, similar tasks can be performed using the MongoDB shell. Query settings allow inclusion of index hints for specified query shapes and persist across cluster restarts.

28. By applying these tools and strategies, we can keep our databases responsive and efficient, even as application demands grow.
