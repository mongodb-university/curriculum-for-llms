---
title: "Monitoring Query Performance with MongoDB Atlas Metrics and Real-Time Panel"
lesson_number: 2
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 891
date_updated: 2025-05-22
learning_objectives:
  - Access the Atlas Metrics panel
  - Access the Real-Time panel
  - Identify metrics related to monitor for query performance
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
  lesson: https://learn.mongodb.com/learn/course/monitoring-tooling/monitoring-tooling/monitoring-query-performance-with-mongodb-atlas-metrics-and-real-time-panel
---

1. MongoDB Atlas makes it easy to monitor all your essential metrics. In this video, we’ll use the Atlas Metrics and Real-Time panel to monitor query performance. Let's get started.

2. We’ll focus on a few key metrics for query performance including Query Targeting, Opcounters, CPU usage, and Memory Utilization. Don’t worry if you’re unsure what these metrics are, we’ll explain them later in the video.

3. First, we’ll use the Atlas Metrics panel to select the metrics we want to monitor. Then, we’ll performance test our application and view the impact this has on our metrics.

4. To get to the Atlas Metrics panel, we need to login to Atlas. Once logged in, from our Clusters page, we navigate to our application's cluster. In this case, our cluster is the Performance-Skill cluster. When we find our cluster, we click on View Monitoring to go to our Metrics page. The Atlas Metrics page displays charts for a variety of hardware, database, and search metrics that are valuable for assessing the overall health of our system.

5. Most metrics related to Query Performance are automatically displayed on the Atlas Metrics page. This is where we see Query Targeting, OpCounters, Process and System CPU, System Memory, Swap Usage, and Query Execution Time. You can also specify the time period and granularity of these metrics, so you can ‘zoom’ in or out over time for the query performance to identify trends or issues.

6. Let's take a closer look at each of these key metrics.

7. Query Targeting tells us how efficiently queries are executing.

8. When we click on the chart information icon for Query Targeting, the chart displays two key ratios. One is the ratio of index keys scanned to documents returned. This shows how efficiently indexes are being used. The other is the ratio of scanned objects, or documents, to the number of objects returned. This shows how many documents had to be examined to satisfy a query versus the number of documents actually returned.

9. This shows the number of index items scanned to the number of documents returned by queries. The scanned objects to returned objects shows the ratio of documents scanned in order to find the correct documents to satisfy the query. For both metrics, a one to one ratio indicates high query efficiency and minimal unnecessary data operations. If we see this value spike, it means the database is scanning large numbers of documents even using the index. This can severely impact the query performance.

10. Next, Opcounters shows us how many CRUD operations are occurring during a specific timeframe.

11. Here we can see that we have few commands executing, but a significant spike in queries. If we identify performance issues in the same window, we can most likely rule out issues related to inserts, updates, and deletes.

12. Next, the Process CPU and System CPU metrics can tell us if our operations are consuming excessive CPU resources.

13. Here’s an example of how these metrics may look in Atlas. It is normal to see the CPU values increase as our load increases but excessive spiking could indicate issues with query performance.

14. Finally, we have the network traffic metric. This lets us see how many requests are coming into the database and how much data was transferred in or out over the wire during that period. High levels of network traffic can affect query performance by increasing latency, so it’s worth checking this metric out if you experience issues.

15. These metrics give us a snapshot of the database performance at a given moment. But, if we need to see what is happening now, we need to use the Real Time panel.

16. The Real Time panel shows us real time data about query performance. The system metrics are displayed at the top of the page, operational metrics are on the left, and collection specific information is displayed on the right. While we can see some variance in the chart data, the ranges are actually quite small, and we can see that the action is occurring in the admin and config databases. Let's fire up our testing application.

17. Almost immediately, we can see a rise in the number of operations occurring against our database, and the products collection is at the top of the hottest collections.

18. If we look at our system metrics at the top, we can see the number of connections has risen significantly, indicating multiple users connecting from one of our application servers. This leads to an expected spike in the CPU usage as those users begin sending queries to our database.

19. By looking at the hottest collections, we can see that the products collection in our database is now the most utilized collection on the server.

20. When the real-time metrics show dramatic spikes in CPU or a large increase in query execution times, our next step is to identify the problematic queries. Check out our skill on Query Optimization for more details.

21. Fantastic! In this video, we learned how to access and interpret key metrics in MongoDB Atlas to monitor query performance. Then, we explored using the Real-Time Panel to observe immediate impacts of application activity on these metrics.
