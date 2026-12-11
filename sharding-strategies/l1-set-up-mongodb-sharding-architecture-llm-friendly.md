---
title: "Set up MongoDB Sharding Architecture"
lesson_number: 1
skill: sharding-strategies
kind: video_script
word_count: 379
date_updated: 2025-05-02
learning_objectives:
  - "Explain the core components of a sharded cluster, including how shards store data, mongos routes queries, and config servers manage cluster metadata."
  - "Deploy a sharded cluster using MongoDB Atlas by selecting an appropriate cluster tier, configuring sharding settings, and determining the optimal number of shards for your application workload."
  - "Evaluate key performance metrics to determine when to scale horizontally by adding shards."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/sharding-strategies
  lesson: https://learn.mongodb.com/learn/course/sharding-strategies/sharding-strategies/training?page=1
---

1. In this video, we’ll set up a sharded cluster via MongoDB Atlas, focusing on our example application: LeafyBank.

2. The LeafyBank app provides online banking services. From the start, LeafyBank anticipates they will have to scale. They start off with thousands of users. Their application becomes very popular and after a few years, they gain millions of users.  They decide it is time to shard.

3. Let’s walk through how LeafyBank sets up a cluster for sharding.

4. As a first step, we’ll open the Atlas dashboard. On the left-hand side, under your project, you’ll see the option for Clusters.  Select “Create.”

5. For the tier, we’ll need to select an M30 or higher. The M30 tier is the minimum for deploying a sharded cluster in MongoDB Atlas. We’ll name the cluster LeafyBank, and then move on to the Advanced Configurations page.

6. Here, under Additional Settings, we’ll toggle the “Shard Your Cluster” option.  Next, we’ll select the number of  shards. The number of shards and tier size we select will directly impact the workload our cluster will be able to handle.

7. So, how do we determine how many shards to deploy?

8. The more shards we have, the more distributed our data will be. This allows us to handle larger datasets and greater read and write throughput by balancing the load across multiple machines.  However, more shards also introduce additional complexity, as we’ll need to maintain more hardware resources and keep track of data distribution. For simplicity, it is recommended to start with a single-shard cluster for new applications. Consider adding more shards when resource utilization reaches 60-70%. We need to find the optimal number of shards for our use case.

9. Let’s say that LeafyBank chooses 1 shard to start, knowing they can add more shards later. So here we’ll select 1 shard.   You’ll notice that with just 1 shard. Atlas will automatically set up a config shard, or embedded config server, for you. This saves on costs and resources.

10. When we select Create Cluster, Atlas automatically sets up the shard, config server, mongos instance, and other infrastructure needed for sharding except for the shard key.

11. With that, LeafyBank officially has a sharded cluster!
