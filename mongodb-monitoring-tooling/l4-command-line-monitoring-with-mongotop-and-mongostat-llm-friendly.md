---
title: "Command-Line Monitoring with mongotop and mongostat"
lesson_number: 4
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 868
date_updated: 2025-06-12
learning_objectives:
  - Use mongotop to identify most active collections in terms of reads and writes
  - Use mongostat to observe trends in number of operations per second and assess overall performance of a MongoDB instance
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
  lesson: https://learn.mongodb.com/learn/course/monitoring-tooling/monitoring-tooling/command-line-monitoring-with-mongotop-and-mongostat
---

1. Sometimes, you may need to shift your focus from monitoring performance at an application level, or the database level, to the MongoDB instance level.

2. In this video, we’ll monitor our MongoDB database using command line tools like mongostat and mongotop. We’ll also discuss other command line tools like the MongoDB CLI and Atlas CLI tools. Let's dive in.

3. mongostat and mongotop work directly from the command line and provide insights into all databases and collections. They offer a high-level view of your database's health and can be added into scripts and automation workflows.

4. These command-line tools help during deployment processes, and for quick spot-checks when investigating specific issues.

5. `mongostat` provides a real-time snapshot of your MongoDB server, showing the number of operations per second like inserts, updates, and queries. Think of it as a live dashboard of your database's activity. Check out the MongoDB documentation for details on how to install this for your operating system.

6. Once installed, we can execute mongostat by supplying our connection string as the argument for mongostat as seen here.

7. Mongostat polls the nodes in our cluster every second and displays the information to our terminal.

8. As you can see, mongostat returns a pretty extensive output. Our documentation has a full breakdown of what each of these metrics represents.

9. For our purposes, let’s look for sudden increases in any of these metrics.

10. For example, a significant jump in `insert` operations might correlate with a batch import of new products into your inventory system. If we notice a corresponding increase in the query or write queues, it could mean the database is struggling to keep up with those operations.

11. Mongostat is great for observing trends over time and identifying a baseline performance of our MongoDB instance. It works complementary with our Atlas tools, and Ops Manager, so when we see a spike, we can use those tools to analyse Atlas metrics and find queries that are causing these spikes.

12. While `mongostat` gives you an overview of server activity, `mongotop` provides insights into read and write operations *per collection*. Mongotop helps us identify which collections are the most active in terms of reads and writes.

13. We can execute mongotop by providing the command name and connection string as we see here.

14. The output for mongotop is lighter than mongostat. The metrics are broken down by collection, followed by the time spent in operations for that collection. The time values are broken down into total operational time, time spent on reads, and time spent on writes so we can easily see what our most active collections are.

15. Collections with consistently high read or write times when compared with our baseline are candidates for further investigation.

16. For example, after running our performance test, we see this collection frequently shows high read times when compared to our baseline average of single digit times. This would indicate that queries on this collection are inefficient or that it is accessed very heavily. Similarly, high write times on this collection suggests an issue with our indexes on that collection.

17. By using mongotop to identify the most active collections in terms of reads and writes, we get a clear picture of how well each collection is performing. High read or write times on a particular collection could indicate the need to refine the indexes used on that collection, change how we structure our queries, or even the need for a full schema review.

18. So, we've seen how `mongostat` and `mongotop` provide us with real-time visibility into our database. Now, let's explore the MongoDB Atlas CLI and MongoDB CLI.

19. The MongoDB Atlas CLI and MongoDB CLI allow you to manage your deployments from the command line. These tools are particularly useful for setting up alerts, managing configurations, such as your cluster tier, and performing administrative tasks on databases, like creating or deleting clusters.

20. These CLI tools offer much of the same functionality you’ll find in UI-based tools such as the Atlas user interface, Cloud Manager, and Ops Manager as you can see in this table.

21. While these command-line tools are useful, it's important to understand their limitations compared to the Atlas tools we explored earlier. Command-line tools like mongostat and mongotop provide real-time snapshots but don't store historical data for trend analysis. They also lack the visual representations and query-specific insights available in Atlas.

22. When troubleshooting specific performance issues, we often start with Atlas to identify problematic time periods and collections, then complement that with mongostat and mongotop for real-time monitoring during our investigation and remediation efforts.

23. Great job! In this video, we shifted our focus from application-specific query analysis to a broader, database-level perspective by exploring command-line monitoring tools.

24. We began by understanding how `mongostat` provides a real-time snapshot of MongoDB server operations. This helps us observe trends in the number of operations per second and assess overall performance of a MongoDB instance. Then, we looked at how `mongotop` offers collection-specific insights into read and write operation times. Finally, we took a quick look at the MongoDB Atlas CLI and Mongo CLI and compared their functionality to other tools in the MongoDB ecosystem.
