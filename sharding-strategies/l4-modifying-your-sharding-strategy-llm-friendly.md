---
title: "Modifying Your Sharding Strategy"
lesson_number: 4
skill: sharding-strategies
kind: video_script
word_count: 677
date_updated: 2025-04-07
learning_objectives:
  - "Learn how to use reshardCollection to change your shard key and redistribute data across your cluster."
  - "Understand the required setup steps, including disabling the balancer and connecting to a mongos router before initiating reshardCollection."
  - "Determine when to incrementally refine an existing shard key versus when to fully reshard to correct poor key selections."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/sharding-strategies
  lesson: https://learn.mongodb.com/learn/course/sharding-strategies/sharding-strategies/training?page=4
---

1. To see resharding in action, let's go back to our LeafyBank example and look at a common use case.

2. Let's say that when LeafyBank sharded their messages collection, they had heard a unique value was important for a shard key and decided on the MongoDB generated _id field. While _id values tend to have high cardinality due to their uniqueness, they monotonically increase over time, so LeafyBank used the hashed distribution option to try and balance the data across shards.

3. However, just because a value is unique doesn't make it a good shard key. Plus, hashing the value only really helps when you have cases with sequential inserts, such as timestamps, where new or frequently accessed data would naturally cluster onto a single shard.

4. For LeafyBank's workload, since _id is not a frequently accessed field they experience many scatter gather queries. System resources are under pressure, and queries are taking longer to run. On top of that, the hashed value created an unnecessary index that is also straining resources.

5. Given all these issues, LeafyBank needs to reshard the entire collection.

6. Using the configureQueryAnalyzer and analyzeShardKey commands, LeafyBank's developers reevaluate the collection's query patterns, and determine that  { userId: 1 } would be a much better shard key.

7. Now that they have identified the new shard key, they can  begin the resharding process using the MongoDB Shell. You can complete the process using database admin commands or through a driver, but for the purpose of this example we will be working within the shell. Let’s walk through the process. Keep in mind, if your collection doesn’t have an index on the shard key already the resharding operation will create one automatically.

8. First we open the terminal, launch the MongoDB Shell and connect to the mongos instance.

9. Then, we have to stop all migrations in the cluster before starting the resharding process. To do so, we stop the balancer using the stopBalancer() command.

10. While connected to the mongos, we run the reshardCollection command with the new shard key {userId: 1}.

11. To monitor the resharding process, we can use the $currentOp pipeline stage.  This output will include totalOperationTimeElapsedSecs, which shows the duration of the operation time in seconds. The output will also show remainingOperationTimeEstimatedSecs, which is a best-guess for how many seconds are left in the resharding process.  It is returned as -1 when a new resharding operation starts and it is yet to calculate the remaining time.

12. Throughout the resharding process, the estimated time to complete the resharding operation decreases.  To ensure data consistency and integrity, when the remaining time to finish resharding across all shards is estimated to be under 500ms, the resharding coordinator begins the critical section. During the critical section, the coordinator temporarily blocks writes on the source collection. Then it will complete any remaining catch-up. Once that is done it drops the source collection, and renaming the temporary resharded collection to take its place.

13. I want to mention that in earlier versions of MongoDB, the critical section begins when there is less than two seconds remaining. During this time, writes are temporarily blocked.

14. To see whether the resharding operation completed successfully, let’s check the output of the sh.status() method.

15. If resharding has completed successfully, the output lists the new shard key for the collection. You can see the shard key is { userId: 1} We’ve successfully resharded!

16. Now, it's important to remember to go back and enable the balancer again to keep your collection balanced across all shards by data size.

17. With resharding complete, LeafyBank's  messages collection is now better equipped to handle their growing workload. This will ensure smoother operations and improved performance across all shards.
