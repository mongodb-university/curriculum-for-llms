---
title: "Introduction"
lesson_number: 0
skill: vector-search-performance
kind: video_script
word_count: 365
date_updated: 2026-04-01
learning_objectives:
  - "Manage index size to ensure low-latency retrieval. Explain the importance of ensuring vector search indexes fit into available memory (RAM) for low-latency retrieval and implement strategies to manage index size to meet memory constraints in production environments."
  - "Leverage Search Nodes to improve performance for vector search workloads. Select the optimal deployment approach for your vector search workload based on your performance requirements. Learn to compare a search node architecture versus a coupled architecture where your operational and search workloads are co-located on the same nodes as your core database nodes."
  - "Reduce memory footprint using quantization and partial indexing. Apply scalar quantization and BSON BinData vectors, or leverage MongoDB views, to optimize index size and control memory consumption."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-performance
---

1. Hey there! My name is `instructor_name` and I'm a `instructor_role` at MongoDB. In this skill badge, we'll explore how to build MongoDB Vector Search deployments that stay fast — not just in development, but at production scale.

2. Building a vector search feature that works is only half the battle. The moment your collection grows and your indexes outgrow available memory, query latency stops being predictable. Users start filing tickets. Response times spike. The root cause isn't always obvious, and the fix isn't always what you'd expect.

3. This skill badge is about understanding what's happening inside MongoDB Vector Search when a query runs, and knowing what to do when things slow down. We'll trace performance problems to their source, compare deployment architectures, and apply concrete optimization techniques.

4. Here's what we'll cover:

5. We'll start by building the foundation: how MongoDB Vector Search works under the hood. You'll learn how HNSW indexes enable fast approximate nearest-neighbor search and why RAM availability is an important factor in query latency.

6. From there, we'll build a diagnostic playbook using Atlas Metrics to trace a user-reported slow query through Search System Memory, Index Size, Page Faults, and CPU, all the way to a root cause.

7. Next, we'll compare co-located nodes and dedicated Search Nodes, explaining how your deployment architecture directly affects how much memory is available to `mongot` and your vector indexes.

8. Then we'll cover quantization, a technique that reduces the number of bits used to store each vector dimension.

9. After that, we'll put quantization into practice and walk through both approaches: automatic quantization using a field in your index definition, and pre-computed quantization using BSON BinData vectors.

10. Then, we’ll look at MongoDB views as a tool for partial indexing. You'll see how to control exactly which documents enter your HNSW graph.

11. We'll close by pulling everything together into a decision framework: given your constraints, your data model, and your scale, which tool -- or combination of tools -- is the right fit?

12. In this skill badge, you'll learn concepts through detailed videos and then take a short skill check to demonstrate your knowledge. After passing the test, you'll receive an official Credly badge to share on LinkedIn. Let's get started!
