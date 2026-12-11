---
title: "Distribute Data in a Sharded Cluster"
lesson_number: 2
skill: sharding-strategies
kind: video_script
word_count: 328
date_updated: 2025-05-02
learning_objectives:
  - "Learn how to split and balance your collection across multiple shards using the `shardCollection` command."
  - "Understand when and how to build shard key indexes before sharding, including using `createIndex` for existing data or relying on automatic index creation for empty collections."
  - "Discover how to assign non-sharded collections to specific shards using the `moveCollection` command introduced in MongoDB 8.0."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/sharding-strategies
  lesson: https://learn.mongodb.com/learn/course/sharding-strategies/sharding-strategies/training?page=2
---

1. With 10 million users, LeafyBank set up a sharded cluster and added shards as they have grown. In LeafyBank’s application, users receive many messages including monthly statements, fraud alerts, low balance alerts, and more. So, LeafyBank decides to partition their messages collection across shards.

2. To do that, they have to use the shardCollection command in the MongoDB shell. In this video, we’ll show you how to perform this step.  For the purpose of this walkthrough, we’ve already connected to mongosh.

3. First, every shard key must have a matching index if the collection is not empty. This helps efficiently route queries, distribute data evenly, facilitate document migration, improve performance, and enforce unique constraints where needed. Since LeafyBank’s messages collection already has data in it, we need to use the createIndex() command to index the shard key we have in mind: { userId: 1 }.  Note that if a collection has no data, the shardCollection command creates the index automatically.

4. Then, we run the command to shard and define the shard key for the messages collection. This command ensures the messages collection is distributed across the configured number of shards based on the shard key, userId. By sharding the collection using this field, MongoDB balances the data evenly. This optimizes performance and reduces the risk of hotspots, which are areas within the data distribution that receive disproportionately high amounts of load.

5. After a collection is sharded, the MongoDB data balancer, a component of a sharded cluster, works behind the scenes to balance the collection by data size across all shards. As write operations occur, they insert and delete data. A collection is considered balanced if the difference in data between shards for that collection is less than three times the configured range size for the collection. When this happens, the balancer moves data to prevent any single shard from becoming a bottleneck, which are points of congestion that slow down system performance.

6. The most important aspect of your shard key is that it’s optimal for your read and write operations. This alignment significantly impacts the performance of your sharded cluster. We’ll cover how to choose an effective shard key later.
