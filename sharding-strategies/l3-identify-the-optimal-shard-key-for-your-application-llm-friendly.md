---
title: "Identify the optimal Shard Key for your application"
lesson_number: 3
skill: sharding-strategies
kind: video_script
word_count: 1122
date_updated: 2025-05-02
learning_objectives:
  - "Learn how to select a shard key that spreads reads and writes balanced across your cluster to optimize database performance."
  - "Understand how to evaluate application query patterns early to choose a shard key that scales cleanly as your data grows."
  - "Determine when to use ranged sharding, hashed keys, or zoned ranges based on your specific access patterns."
  - "Use diagnostic commands to analyze real query traffic, assess key characteristics, and verify read/write distribution before finalizing your choice."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/sharding-strategies
  lesson: https://learn.mongodb.com/learn/course/sharding-strategies/sharding-strategies/training?page=3
---

1. Here we have an example document from LeafyBank’s messages collection. LeafyBank could choose any of these fields as a shard key to shard data on. But each choice comes with benefits and tradeoffs.

2. For example, using timestamp as a shard key with { timestamp: 1 } might seem useful for chronological access patterns, like retrieving the latest notifications of customer credit card transactions to detect fraud.  However, it can lead to uneven insert distribution, with recent timestamps concentrating on one shard.

3. They could also choose a compound shard key like { userId: 1, category: 1 }. This shard key uses multiple fields to influence data distribution, which can improve query efficiency when both fields are frequently queried together. However, adding the field, category, might overcomplicate matters as it could lead to more fragmented query paths and increased complexity in balancing the shard load.

4. If access patterns primarily focus on users, a single-field shard key like { userId: 1 } is sufficient as long as the field has a high cardinality. It efficiently distributes data by user, ensuring queries that target user messages are optimally routed.  For LeafyBank, userId would be a great shard key to select.

5. In this video, we'll guide you through using the configureQueryAnalyzer and analyzeShardKey commands in MongoDB. Together, these commands operate as a shard key analyzer by providing metrics about shard key performance so that you can make the best choice for your application.

6. These commands can be run on any cluster, but for now, we'll demonstrate with a MongoDB Atlas cluster using an example from our LeafyBank app.  By the end of this video, we’ll have found an optimal shard key for LeafyBank that aligns with their most critical queries.

7. First, we enable query sampling using the configureQueryAnalyzer command. This has to be kept enabled for a reasonable amount of time to capture the typical workload.

8. Let’s examine the 'messages' collection in the LeafyBank app. We'll configure the query analyzer for this collection by setting mode to "full", which analyzes all query types, and samplesPerSecond: 50, sampling 50 queries per second.

9. For the purpose of this video, assume we have allowed the command to run for a few days. Now we can retrieve sampled queries with the $listSampledQueries aggregation stage.

10. With these samples, we can see the predominant query patterns. We'll focus on the most critical reads and writes:  Retrieve a year’s worth of messages so users can review their statements, notifications, and alerts.  Retrieve unread messages so users can catch up on messages. Insert new transaction alerts into the database to keep users informed of account activities in real-time.

11. Next, we'll use the analyzeShardKey command to evaluate shard key candidates.  This command provides insights into key characteristics and read-write distribution by enabling keyCharacteristics and readWriteDistribution options.

12. LeafyBank wants to shard the “messages” collection. They will use analyzeShardKey in the MongoDB shell to evaluate their choices. We will look at {userId: 1} because most of their critical queries query on {userId: 1}. We will first focus on keyCharacteristics by setting keyCharacteristics to true in the analyzeShardKey command. Note that the analyzeShardKey needs an index to produce keyCharacteristics. We’ve already done that for {userId: 1} We’ll also specify sampleSize as 10,000 to demonstrate that you can run the command only on a subset of documents if needed.

13. The results give us information about the key characteristics of the shard key candidate. Let’s go through each: cardinality, frequency, monotonicity, and read and write distribution.

14. For cardinality of the shard key candidate, {userID: 1}, each user has a unique ID. Therefore, this shard key has many values, resulting in high cardinality.

15. For frequency, the numDistinctValues metric indicates the diversity of user activity over time. The mostCommonValues can highlight instances of userId that occur frequently. There is some risk with the shard key of userId. Particular users could be power users. A high volume of messages sent to certain users at particular times could create performance bottlenecks by disproportionately concentrating documents in certain chunks.

16. To evaluate monotonicity, we can look at the monotonicity field in the command’s return.  Here, it indicates that the shard key is deemed "not monotonic," meaning the insertion order of documents does not align predictably with the order of the shard keys.

17. Lastly, let’s turn our attention to readWriteDistribution of the shard key candidates, {userId: 1}. We’ll run the analyzeShardKey command again, this time setting readWriteDistribution to true.

18. First, we’ll focus on our read distribution.

19. For percentageOfSingleShardReads, our analysis shows that 93.5% of reads target a single shard. This suggests efficient queries.

20. For percentageOfMultiShardReads, this percentage is 5, meaning multi-shard reads are only a small percentage. Good!

21. And we are seeing 1.5 percent for percentageOfScatterGatherReads.

22. Lastly, we see an even distribution of reads across shard key ranges looking at the numReadsbyRange sub-metric.

23. As for writeDistribution, we are seeing a good distribution as well. For percentageOfSingleShardWrites: A high percentage indicates efficient, low-latency write operations for LeafyBank, optimizing the insertion of user’s transaction alerts and notifications. Looking at numWritesByRange, for LeafyBank, evenly distributed writes across shard key ranges ensure user’s messages, alerts, and notifications remain balanced, avoiding performance bottlenecks. Moving on to percentageOfShardKeyUpdates: A percentage of one percent indicates that there are minimal updates to a document's shard key value, preventing any document migrations to different shards. This is because userIds are rarely changed.  And lastly, for percentageOfMultiWritesWithoutShardKey and percentageOfSingleWritesWithoutShardKey : A percentage of zero here ensures LeafyBank's writes are not using scatter gathers. This means there are no writes that are not using the shard key to find out which documents to update, avoiding scatter-gather overhead and supporting real-time alert delivery.

24. Having gathered and analyzed these key characteristics and metrics, We’re ready to make a shard key decision.

25. The shard key candidate { userId: 1 } proves to be an excellent choice for LeafyBank's messages collection, thanks to its favorable characteristics. Its high cardinality, due to the many unique values that come with userId, ensures an even distribution of documents across shards. Additionally, the shard key's non-monotonicity means write inserts will not accumulate in one chunk. We did identify a risk looking at frequency, how power users could cause bottlenecks, but when looking at read-write distribution, we found enough favorable metrics to justify the tradeoff.

26. Let's review the steps of using the configureQueryAnalyzer and analyzeShardKey commands to identify a suitable shard key.  Identify a shortlist of shard key candidates. Run the configureQueryAnalyzer to collect real-world query samples over a few days, providing valuable insights into common query patterns that influence shard key selection.  Next, use the analyzeShardKey command to evaluate key characteristics such as cardinality, frequency, and monotonicity, along with read and write distribution metrics.  By synthesizing these comprehensive analyses, you can select a shard key that meets your application's compliance and performance requirements.
