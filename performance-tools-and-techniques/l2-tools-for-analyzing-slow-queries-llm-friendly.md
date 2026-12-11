---
title: Tools for Analyzing Slow Queries
lesson_number: 2
skill: performance-tools-and-techniques
kind: video_script
word_count: 1025
date_updated: 2025-06-13
learning_objectives:
  - Define what constitutes a "slow query" and establish appropriate thresholds for identification
  - Identify the impact of slow queries on the database
  - Configure MongoDB to log slow operations
  - Analyse logs to identify slow operations
  - Use the .explain() method to understand and optimize slow queries
  - Optimize slow queries and verify slow queries have been improved
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/performance-tools-and-techniques
  lesson: https://learn.mongodb.com/learn/course/performance-tools-and-techniques/performance-tools-and-techniques/tools-for-analyzing-slow-queries
---

1. Moving from observation of performance issues to action, this lesson introduces tools to address slow queries. In this lesson, we'll explore command-line utilities and MongoDB Atlas features that give you granular insight into query execution, allowing you to identify slow queries, understand their impact, and take precise steps towards optimization. Let’s get started!

2. A slow query is any read operation that exceeds an acceptable execution time. By default, MongoDB has a threshold of 100 milliseconds. For resource-intensive queries, like aggregations and generating large reports, it may be acceptable to go beyond this limit but these should be carefully reviewed.

3. Slow queries reduce application responsiveness and impact user satisfaction, especially during peak traffic when delays can cascade across systems.

4. Beyond profiling queries, we can use additional tools  for a deeper query analysis including the MongoDB logs, and the explain command.

5. Let's start with the logs. Operations that exceed the 100 millisecond threshold are logged with key details about query execution.

6. We can change the threshold via db.setProfilingLevel if needed. If we set it too high, we won't capture anything below the threshold. But if we set it too low, we risk running out of disk space as we log a higher number of operations. For this example, we will set the threshold to 150 milliseconds.  This change will persist until the next server restart.

7. When evaluating log output, we want to pay attention to particular fields. "slow query" or "SLOW\_OPERATION" signifies that the command surpassed the slow operation threshold. executionTimeMillis shows the actual time the command took to execute. ns contains the database and collection name, and query or filter indicates the query pattern used.

8. A simple way to extract slow query entries from MongoDB logs is to use a command line tool. For Unix systems this could be a grep command like this; the grep command, the string being searched, and the path to the log file. This retrieves all lines where MongoDB flagged a slow query in the log file. Each JSON entry is a single line and is hard to parse.

9. To make it easier to read, we can use the jq command. JQ is a popular command line processor for JSON. When we  pipe the grep output into jq, the output is pretty printed and easier to read. But it is still so much information that we had to split it over 5 slides just so you could read it!

10. Let’s filter down the log entries further with jq.

11. We can filter slow operations based on execution time. Here, we use grep to find the slow query entries. We then pipe the output to jq and filter on objects where the workingMillis are longer than 200 milliseconds.

12. As seen from our counts here, this filters the number of log results returned to just the queries exceeding our desired threshold.

13. Finally, since our database supports multiple applications which access different collections, we can also filter log entries by namespace. We can further filter out the information we want to see by supplying a document of fields to jq like this. Now we only see the log entries that contain "slow query" from our desired collection.

14. Here, we see a collection scan was performed, and thousands of documents were examined for a small result set. This suggests adding an appropriate index could optimize the query by avoiding costly collection scans and improving efficiency.

15. The MongoDB log file is great for discovering and analyzing slow queries.  But if we already know the query we want to analyze, we can use the explain method in the MongoDB shell.

16. For example, we have a slow query that matches on fields like address.market and uses range scans on price. We can run the explain command to get information about how the query executes.

17. The output includes detailed metrics and analytics on how the query was  processed. Let’s look at the key pieces of information it provides.

18. ExecutionTimeMillis represents the total duration spent processing, filtering, sorting, and returning query results. High execution times often indicate inefficiencies in query execution.

19. The explain output reveals whether indexes were used or ignored. This helps verify if indexes match the query's filter or sort criteria.

20. DocsExamined vs. nReturned shows the documents scanned versus those returned. This large mismatch signals more possible indexing issues. The ideal is a one to one ratio between these values.

21. Finally, we can see the query stages in the output. MongoDB processes queries in stages, which represent the various operations performed to retrieve the requested data. Here, we see  COLLSCAN, where the database reads the entire collection to find matching documents.

22. The different stages of a query are often tied to performance bottlenecks. Costly stages include  Collection Scans, Index Scans using the wrong index, and Sort Stages. Each of these can have a serious impact on query performance.

23. Collection Scans happen when there is no index to support the query, forcing MongoDB to scan the entire collection. This is problematic for large datasets. Adding an appropriate index is key to improving performance.

24. An Index scan shows MongoDB used an index to find data, which is preferred over collection scans. However, we should verify if the right index is being used for slow queries.

25. Sorting large amounts of data without a matching index can cause slow sort stages and delays. To prevent this, follow the ESR (Equality, Sort, Range) guideline by building indexes specifically for the fields being sorted. This enables MongoDB to quickly retrieve data in the correct order directly from the index.

26. In our example query, the .explain() command reveals inefficiencies. We see a collection scan because there's no appropriate index on address.market or price. Delays will occur during a sort stage that lacks an index because the entire sorting process has to happen in the computer's memory. By analyzing these indicators, we can determine actionable steps to optimize the query, such as adding a compound index on address.market and price to reduce collection scans and sorting delays.

27. Great job! In this video, we learned about analyzing and optimizing slow queries to improve database performance. First, we used MongoDB logs with grep and jq to identify slow queries and filter relevant data.Then we utilized the db.collection.explain() method to dive deeper into query execution plans and identify inefficiencies like collection scans and missing indexes.
