---
title: Tools for System Monitoring
lesson_number: 3
skill: performance-tools-and-techniques
kind: video_script
word_count: 1324
date_updated: 2025-06-17
learning_objectives:
  - Identify resource bottlenecks that affect query performance
  - Use Atlas Query Insights to analyze performance metrics
  - Identify different metrics in MongoDB and MongoDB Atlas
  - Use Atlas Real-Time feature to monitor real-time changes
  - Use mongostat to understand server statistics in self-managed environments
  - Use mongotop to analyze collection-level activity in self-managed environments
  - Create alerts to proactively detect performance degradation
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/performance-tools-and-techniques
  lesson: https://learn.mongodb.com/learn/course/performance-tools-and-techniques/performance-tools-and-techniques/tools-for-system-monitoring
---

1. If your system resources aren't able to handle peak load demands, you need to dig deeper to find the root cause of the resource saturation in your cluster.  In this video, we'll explore tools to help diagnose performance issues related to memory, CPU, disk I/O, and network utilization.  We'll explore MongoDB Atlas tools and command-line tools like \`mongotop\` and \`mongostat\`. Then, we will discuss setting alerts in Atlas to stay ahead of future issues. Let’s dive in!

2. Overloaded system resources, like CPU, memory, disk I/O, and network bandwidth, directly impact database performance with queries slowing down, leading to higher latency and a less responsive application.

3. Insufficient memory is a common culprit for performance issues. It causes increased use of slower disk operations, potentially causing disk I/O bottlenecks.  It can also cause the CPU to be fully utilized, leading to increased wait times for operations and lock contention. Memory issues can worsen network delays by slowing down data processing before transmission.

4. Memory is also a critical resource for effective caching.

5. MongoDB relies heavily on efficient caching to maintain high performance. When our memory capacity is insufficient, the database is forced to retrieve data from the disk more frequently which is much slower. When this happens, it usually means our caching mechanisms aren't working optimally because there isn't enough memory to hold frequently accessed data.

6. To optimize memory and caching, our goal is to ensure our indexes cover most query patterns. This reduces the working set size, which is the portion of indexes and documents frequently used by the application. An optimized index strategy significantly reduces the amount of data that is loaded in memory. For more details on how to structure indexes to cover queries, check out our Indexing skill.

7. This is why it's important to monitor memory consumption metrics, as efficient indexing reduces the amount of data in memory.  To accurately identify system bottlenecks, it's crucial to correlate memory metrics with other indicators like slow query performance and disk I/O.  All these resources are interconnected, meaning that identifying the true bottleneck is often an art, rather than a one-size-fits-all solution.

8. To effectively troubleshoot and optimize a database under load, it's critical to understand these factors. That's why we rely on monitoring tools to detect and diagnose bottlenecks.

9. MongoDB Atlas offers features to help us evaluate performance and pinpoint memory-related inefficiencies. It's a great place to start your high-level analysis. We will use Query Insights, Cluster Metrics, and Real-Time Monitoring dashboards to show an example of how to identify bottlenecks using data correlation.

10. The Query Insights page, specifically the Namespace Insights view, is a useful dashboard including key metrics to understand the workloads in our cluster. Here, we monitor latency and operation counts by namespace.  This helps identify which collections or queries are executing slowly.

11. If memory utilization is consistently high, tracking slow queries can reveal where indexes, data modeling, or caching optimizations are required.

12. Additionally, the cluster Metrics page provides an easy way to correlate multiple system metrics, and reveals how server memory is distributed. If we see spikes in CPU or memory usage at the same time as we see collection latency in the namespace page like we do here, it can signal a problem between our cache, our working set, and the queries being executed from our application. This can indicate insufficient resources for the workload.

13. Atlas also offers the Real-Time Monitoring panel for live insights into system-level and query-level operations. This dashboard includes metrics like CPU usage, memory consumption, query latencies, and connections. By looking at system metrics like Connections and CPU Utilization, you can see how user traffic impacts hardware during peak times. Often, spikes in query execution time directly correlate with increased memory and CPU usage when your system is constrained.

14. The Real-Time Monitoring panel provides a quick way to identify hot collections and start troubleshooting immediately. If combined with alerts, these panels can help you detect and respond to issues before they noticeably impact performance.

15. For non-Atlas instances, or when you need more granular control, mongotop, mongostat, and command-line tools like btop  are valuable for monitoring memory constraints and system utilization.

16. To find our hot collections like we did with Atlas, let's use the mongotop command. Mongotop monitors latency for read and write operations by reporting the time MongoDB spends accessing each collection, helping us identify which collections are consuming the most resources and potentially causing performance bottlenecks. For example, If a collection is accessed frequently and has high latency, optimizing query filters and indexes can reduce memory usage and improve performance.

17. The mongostat tool provides real-time statistics on MongoDB server activity.

18. We can run mongostat to get insights about resource utilization directly related to memory. These include Flushes per second, and  Virtual  Memory usage. Each can impact our system in different ways.

19. A high flush rate is a strong indicator that our system lacks sufficient memory, forcing excessive disk writes. And, if our data and indexes don't fit within the available resident memory, it means our database is relying more on disk, negatively affecting performance.

20. Heavy reliance on virtual memory means our server is swapping data to disk, which is significantly slower than RAM. This is a clear sign that we need to add more memory or optimize queries to reduce your working set.

21. For broader insights into system resource usage, popular command line tools like btop  have a lot to offer.  btop in particular shows active processes, memory allocation, CPU usage, and more in Unix-like systems, giving us visibility into how MongoDB competes for resources on the server. It is likely that you may need to use a different tool depending on your deployment and OS of preference. But the fundamentals remain the same.

22. In btop, we should pay close attention to CPU utilization, Memory Usage, and Swap Usage. But, we want to look at this from a holistic system level as well as at the MongoDB process level.

23. We need to determine if spikes in CPU usage are tied to computationally expensive queries or large workloads. We also need to look for excessive consumption of physical memory, as this can lead to swapping and slow disk I/O. If we see high swap usage, it indicates the server is under heavy memory strain and may need additional RAM.

24. By combining these tools, we can identify  bottlenecks and take corrective steps, such as creating indexes, optimizing inefficient queries, and upgrading hardware like RAM or disk storage.

25. To ensure you're always ahead of performance degradation, it's essential to translate these insights into actionable warnings by setting up alerts.

26. Alerts can notify us of high memory usage, excessive CPU demand, or I/O bottlenecks. They allow us to respond proactively during peak loads.

27. For example, Memory threshold alerts can warn if the system consistently approaches RAM limits. Disk I/O alerts can signal heavy read/write activity, prompting us to evaluate indexes or upgrade disk tiers. Query latency alerts can help catch unoptimized queries impacting performance.

28. Monitoring your system resources is essential for maintaining database performance. By using tools like MongoDB Atlas metrics, mongostat, mongotop, and popular command line tools like btop, you gain visibility into resource constraints and can take action to mitigate hardware limitations. While there is a science to Identifying bottlenecks, it is also an art in itself. The analysis we did above serves as a foundational example, understanding that real-world scenarios often present unique complexities that demand a deeper, more tailored approach.

29. Great Job!...in this lesson, we learned about the tools for performance monitoring our MongoDB instance.  First, we explored how insufficient hardware, especially memory, can cripple database performance, leading to slow queries and high latency.  Then, we dove into specific Atlas tools like Namespace Insights, Cluster Metrics and Real-Time Monitoring to pinpoint troublesome collections and give you a live pulse on your system's health.  For self-managed setups, we covered command-line tools like mongotop, mongostat, and btop to uncover memory pressure.  Finally, we learned that setting alerts proactively can help address issues before they impact users.
