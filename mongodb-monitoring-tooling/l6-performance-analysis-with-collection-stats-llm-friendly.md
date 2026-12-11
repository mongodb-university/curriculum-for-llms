---
title: "Performance Analysis with Collection Stats"
lesson_number: 6
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 427
date_updated: 2025-06-10
learning_objectives:
  - Use db.collection.Stats() to identify how efficiently a collection and indexes are using resources
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
  lesson: https://learn.mongodb.com/learn/course/monitoring-tooling/monitoring-tooling/performance-analysis-with-collection-stats
---

1. Sometimes, we have to get even more granular and examine the specific collections.

2. In this video, we’ll use the db.collection.stats() helper method to provide information about a single collection since the last server restart. This is useful for assessing the performance of high-traffic collections.

3. To do this, we run the db dot collection name dot Stats() method in the MongoDB shell. The output for collection stats is quite extensive, but we can also append a category name to the method to limit the results. Let’s look at some useful categories to monitor, including storageSize and IndexStats,.

4. Let’s run collection stats on the orders collection. We can look at storageSize to tell us how much disk space that a specific collection is using. If a collection has a disproportionately large storageSize, it might indicate inefficiencies in how we're storing data.

5. In this example, we see that the storageSize is surprisingly high. We might find that the orders collection contains a significant amount of historical order data that is rarely accessed. We should consider implementing a data archival strategy to move this older data to a less performance-critical storage tier.

6. The collection stats method also provides a breakdown of each index on the collection, including the total index size and index builds in progress. We can use this information to identify which indexes are being used effectively.

7. In another example, after running collection stats on the products collection, we can see that the `ratings_1` index is the largest index, consuming almost the entire total index size.

8. We should investigate this index further to assess whether its large size is justified. To do that, we’ll use IndexStats to see how often it’s being used.

9. Here, we’re using IndexStats to learn more about the ratings_1 index. We can see that `ratings_1` is never used so it’s not improving query performance.

10. While you may be tempted to immediately drop this index to reclaim the space and resources it uses, MongoDB recommends that you use the hideIndex() method to evaluate the impact of dropping an index before actually doing so.

11. Here, we’re using hideIndex() to hide the index from the query planner so that it will not be used to support our queries. If, after testing, we see that hiding the index has no impact on performance, we can use the dropIndex method to delete the index.

12. Congratulations! In this video we explored the db dot collection dot stats() method to examine specific collections, gaining insights into their storage characteristics and index usage for performance tuning.
