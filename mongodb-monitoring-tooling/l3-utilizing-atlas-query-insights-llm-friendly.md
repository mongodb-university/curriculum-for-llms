---
title: "Utilizing Atlas Query Insights"
lesson_number: 3
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 520
date_updated: 2025-06-12
learning_objectives:
  - Use query insights to identify query performance issues
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
  lesson: https://learn.mongodb.com/learn/course/monitoring-tooling/monitoring-tooling/utilizing-atlas-query-insights
---

1. When we ran a performance test on our application, we saw spikes in our Query Targeting and CPU metrics on the Atlas metrics panel. While this is useful, it doesn’t give us all the information we need. In this video, we’ll use Query Insights in Atlas to dig deeper and identify the cause of these spikes. Let's get started!

2. MongoDB Atlas's Query Insights allows users to monitor, manage, and optimize database performance directly from the Atlas user interface. Query Insights provides detailed namespace-level metrics so you have a greater understanding on how well your database is performing.

3. Query Insights comprises two different features. The first is the Namespace insights, which provides collection-level latency statistics and a view of performance trends over time. The other is the Query Profiler, which provides a view of slow and inefficient queries in a cluster over an extended time period. Let’s see it in action!

4. First, we navigate to the Query Insights page for our cluster. The page has two tabs, one for the Namespace Insights and one for the Query Profiler.

5. Here on the namespace insights tab, we see two charts and a table. These contain information for the most active namespaces in our cluster. The charts show different namespaces in different colors and we can see the legend if we hover over the chart values. If we want to add additional namespaces to the chart, we do so by pinning them in the table right here.

6. By clicking the dropdown, we can choose which metric we want to observe. We can also choose which types of operations we want to see. Since we are concerned about slow queries, let’s focus primarily on read operations and look at the total latency and operation count metrics.

7. The metrics were relatively stable until here, when a spike occurred on both charts. Our initial performance test shows a clear spike in total latency and operations on that specific collection.

8. Since we know *when* the spikes happened, we’ll switch to the Query Profiler tab to investigate *why* it happened.

9. The query profiler page shows metrics related to specific queries. While the default chart shows operation execution time, we can also select and view other available metrics.

10. Let's analyze the documents examined to returned documents ratio during the period of increased query latency. Look here, an obvious outlier is apparent. Clicking on that data point shows more about the query, revealing a high documents examined to returned ratio. To dive deeper, let’s click 'view more details.

11. It looks like this particular query has no index coverage, so creating an index could significantly improve its performance.

12. We can pin this namespace on the namespace insight page, making it easy to find when we want to test the query again in the future. For example, after an index has been created to support it.

13. Great Job! In this video, we used Query Insights to look closer at our performance spikes. Specifically, we learned how to use Namespace Insights to identify the problematic collection and then the Query Profiler to pinpoint the inefficient query causing the issue.,.
