---
title: "Introduction"
lesson_number: 0
skill: sharding-strategies
kind: video_script
word_count: 605
date_updated: 2025-04-07
learning_objectives:
  - "Set Up MongoDB Sharding Architecture. Explain MongoDB’s sharding architecture and the deployment process of a sharded cluster."
  - "Distribute Data in a Sharded Cluster. Explain how to partition data across shards and manage unsharded collections within a sharded cluster."
  - "Identify the Optimal Shard Key for Your Application. Implement the optimal shard key and data distribution option for your application's requirements."
  - "Modify Your Sharding Strategy. Adapt your sharding strategy by resharding your collection with a new shard key, or by refining an existing shard key for evolving application demands."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/sharding-strategies
---

1. Welcome! We’re excited to help you learn how to implement sharding, MongoDB’s horizontal scaling solution for modern applications.

2. My name is `instructor_name`. I’m a `instructor_role` at MongoDB, and I’ll be guiding you through this skill badge.

3. Have you ever wondered how massive applications like banking systems, social media platforms, or e-commerce giants handle millions of users and endless streams of data without crashing? It’s because of scaling strategies such as sharding.

4. Sharding, a type of horizontal scaling, breaks up data and spreads it across multiple servers.

5. Instead of cramming everything into one overloaded server, MongoDB breaks the data into smaller, manageable chunks, distributing the data across multiple machines. This improves the efficiency of queries by distributing them across the cluster, allowing your database to support growth as your application scales.

6. This technique is crucial for applications with large amounts of data, data that is geographically distributed, and data that handles operation-intensive workloads.

7. In this skill badge, we’ll begin by giving you an overview of sharding architecture in MongoDB. You’ll learn how key components like shards, the mongos router, and the config server work together to provide scalability and high availability.

8. We’ll also walk through how to set up and deploy a sharded cluster, and how to distribute data across shards.

9. From there, we will explore the core concepts to ensure success when sharding in MongoDB: choosing an optimal shard key and implementing a distribution option.

10. The shard key determines how your data is distributed when partitioning across multiple shards. Choosing an inefficient shard key can lead to imbalanced shards and performance bottlenecks. To help you choose the optimal shard key, we’ll show you how to use the analyzeShardKey command.

11. The selection of the shard key is also fundamental to implementing a distribution option. In this skill badge, we’ll cover three options starting with range sharding, the default option for most sharding use cases. We will also cover hashed and zoned sharding, which are versions of range sharding used for special use cases.

12. Finally, we’ll cover what to do if you need to change your shard key. Maybe it’s not efficient enough and therefore causes performance bottlenecks, or maybe your workload changes.

13. In these cases, you need to modify your sharding strategy. We’ll first talk about resharding, which changes the collection's shard key and redistributes all the data based on the new key. We will also cover refining the shard key, which adds additional fields to an existing shard key.

14. Throughout this skill badge, we will apply all the steps to shard successfully with MongoDB to the fictional banking application for LeafyBank.  As a growing banking institution, LeafyBank now has over 10 million users .  LeafyBank's rapid growth has put a strain on their  database. They need to shard to improve performance. Throughout the Badge, we will follow LeafyBank's journey to scale!

15. You will also have the opportunity to practice what you have learned by completing a hands-on lab that presents real-world scenarios.

16. When you’re finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short skill check at the end. After passing it, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

17. Sharding is a game-changer for large-scale applications, allowing databases to handle massive workloads efficiently while maintaining speed and reliability. By completing this badge, you will be able to design a strategic sharding architecture for your workload and implement the right shard key.
