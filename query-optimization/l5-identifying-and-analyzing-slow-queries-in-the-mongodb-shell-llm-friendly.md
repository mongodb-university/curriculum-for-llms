---
title: Identifying and Analyzing Slow Queries in the MongoDB Shell
lesson_number: 5
skill: query-optimization
kind: video_script
word_count: 1101
date_updated: 2025-02-28
learning_objectives:
  - Use and read system profiler data
  - Identify how to use the MongoDB logs together with the system(database) profiler
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/query-optimization
  lesson: https://learn.mongodb.com/learn/course/query-optimization/query-optimization/identify-and-resolve-slow-queries?page=2
---

1. In this video, we are going to identify and analyze slow queries using the MongoDB shell. This is a great option if you're on a workstation with restricted network access, or you’re running an on-prem MongoDB cluster.

2. In this video, you will learn how to use the MongoDB Database profiler, logs, and the explain command in the MongoDB Shell to identify and analyze slow queries. Let’s get started!

3. The Database Profiler is a built-in tool in MongoDB that allows us to collect and analyze data about the performance of operations executed against your database. It records information about query execution times, the number of documents that were examined during the query, whether or not indexes were used, and other metrics that are crucial for performance tuning and optimization.

4. We can configure the profiler to collect data at different levels of detail, depending on the data you want to gather.  The default setting is Level 0, which does not profile any operations.  The most commonly used level is Level 1, which collects data for operations that take longer than a specified threshold. The default threshold is 100 milliseconds.  And finally, there is Level 2, which collects data for all operations, regardless of execution time. This level provides the most detail but can impact performance due to the overhead of logging every operation. Let’s look at an example of it in action!

5. In this case, we’re only looking for slow queries so we’ll set the profiler to level 1 and execute this command in MongoSH. This command sets the profiling level to capture all queries that take longer than 50 milliseconds to execute, rather than the default of 100\. We define this threshold using the slow ms parameter.

6. Once the profiler is enabled, data can be collected immediately. The profiler writes all data it collects to a system.profile collection, a capped collection in each database that stores profiling data on database operations.

7. Now that our workload has been running for a while, we execute this command to retrieve profiler data from the system.profile collection and check which queries have the longest execution time. The command retrieves five queries with the longest execution time, sorts them in descending order.

8. Here are a few key fields we should focus on:  The first is NS, short for namespace. This indicates the database and collection where the query is performed. The next is OP, or operation type, which is  an operation type, such as query, insert, update, or delete. Then, we have command, which represents the query structure itself. Millis gives us the execution time of the query And finally, planSummary, shows a  brief description of the query execution plan.  Let’s see what each of these look like in our data.

9. Here are the values for those fields from our top result: We can see that the operation type was a query on 'sample\_airbnb.listingsAndReviews\_big\_collection' and it  took over 3 and a half seconds because a collection scan was used.

10. Let’s dig deeper into this slow query by running the explain method. The explain method gives us a lot more detail with execution stats about a query.

11. The execution stats help us see that there were no rejected plans during the collection scan.

12. This means the query planner was unable to compute alternative plans using different indexes, or no other suitable indexes were available. Now we know our first step to optimize the query will be to add an index to the collection.

13. We can iterate on this process for any other underperforming queries that we want to analyze. Once we’re done, we will disable the profiler to prevent it from affecting future performance. We can do that by setting the profiling level to 0\.

14. Now let’s shift our attention to logs, which we can also use to identify slow queries in mongosh. By default, MongoDB logs any queries with execution times longer than 100 milliseconds.

15. To find slow queries using log files, we search for the term “slow query” in the logs themselves. From the shell interface, we use the grep command to search for slow queries in the logs.

16. We look for patterns in the log files to help isolate the queries that we want to focus on. These patterns include queries that appear frequently in the logs, queries with high execution times, and queries that scan a large number of documents.

17. For example, we can identify the same slow query as we did previously by looking in the log files and searching for these patterns. But how can we identify them?  An easy way to identify a repeated query when looking in a log file, like this one, is to look for a repeated query hash as seen here, or a repeated filter in the log entry like this one.

18. Queries that are executed often can consume significant resources, which leads to increased load and slower response times for other operations.

19. Next, to identify queries with high execution times, we can look at the workingMillis and durationMillis values. If we were investigating multiple query shapes, it would make sense to prioritize the queries that took the longest, as these would have the greatest impact on overall performance.

20. And finally, to find queries that scan a large number of documents, we can look at the docsExamined value.

21. A high level of documents scanned often indicates that the query is not using indexes effectively. This leads to full collection scans, resulting in excessive CPU and I/O load.

22. Okay, so you've learned how to examine slow queries with the database profiler and logs in the MongoDB Shell. We can also use the execution stats from the  explain() method to get detailed information about the slow query and how it was executed.

23. Let’s execute the last query we looked at with the explain method to analyse it in more detail.  Analysing the execution stats, we can see a collection scan was run, and then a projection was used. The execution time was well over a second, and there were no rejected plans. This information indicates that this query would also benefit from an index. And since it uses  a projection, we may be able to optimize the index, which we’ll do later.

24. Nice work! In this video, we explored how to identify and analyze slow queries using the MongoDB Database Profiler, log files and, by checking the execution stats from the explain command. By leveraging these tools, we can pinpoint which queries need to be optimized and how to go about improving them.  Stay tuned for our next lesson, where we will dive into optimizing these queries.
