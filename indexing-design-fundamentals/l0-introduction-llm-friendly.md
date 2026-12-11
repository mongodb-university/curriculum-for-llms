---
title: Introduction
lesson_number: 0
skill: indexing-design-fundamentals
kind: video_script
word_count: 615
date_updated: 2025-05-09
learning_objectives:
  - Apply Indexing Best Strategies. Apply best practices including identifying the most frequent queries, creating the minimal number of indexes needed to support those frequent queries and understanding how to build efficient compound indexes.
  - Optimize Indexes for Performance. Be able to apply strategies such as ESR (equality, sort, range) when appropriate and know how to create indexes for a specific strategy.
  - Measure Index Performance. Use and interpret the outputs of the tooling such as explain() with your queries to determine if queries are using indexes.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/indexing-design-fundamentals
---

1. Welcome to this course on Indexing Design Fundamentals. My name is `instructor_name` and I'm a `instructor_role` at MongoDB. To understand what an index is, let's start by looking at an analogy.

2. Imagine you're moving to a new place, and you need to pack up all of your belongings. You could just throw everything randomly into boxes, which would certainly save time while you're packing. But once you arrive, it's going to be time-consuming to sort through all of those boxes to find what you need!

3. Or, you could organize your belongings into labeled boxes before you move. It might take a little longer to pack using this approach, but it will be much easier to find what you need later.

4. This is exactly what indexes do in MongoDB - they create an organized structure that allows for quick retrieval of documents when we query a database.

5. Without an index, we would have to search through every single document in a collection in order to find the data that we need - and that takes time and resources!

6. While indexes are an essential part of optimizing query performance, they come with a cost. Just like our packing analogy, they require more work upfront with write operations.

7. So it's important to understand how they impact your system so that you can weigh the trade-offs.

8. In this skill, we'll start with an introduction to indexes in MongoDB. We'll discuss what indexes are, how they optimize query performance using B+ tree structures, the types of indexes available, and the important trade-offs to consider when implementing an indexing strategy for your database workloads.

9. To that end, we will use a messaging application for a financial institution as an example to demonstrate how to apply indexing strategies to a real-world scenario.

10. We'll begin by identifying and analyzing key queries for the application's message collection. Then we'll examine their common patterns and components to determine the minimum number of indexes needed to support critical workloads. We'll also introduce you to compound indexes, which is the index type that we will focus on in this skill.

11. Next, we will explore how to structure compound indexes by ordering fields according to the Equality Sort Range or ESR guideline to optimize query performance. We'll apply this principle to our bank messaging application by analyzing how different field arrangements impact efficiency for our specific query patterns.

12. Next we'll examine how to optimize index size. We'll start by discussing prefix compression and how to leverage it by strategically ordering equality fields from lowest to highest cardinality. We'll also discuss implementing partial indexes to reduce storage requirements.

13. Finally we'll discuss how to create and manage your indexes. Index management in MongoDB involves planning, monitoring, and maintaining indexes as your data and application evolve. We'll show you some of the tools and methods that you can use to manage your indexes.

14. Once you're done, you'll have opportunities to practice creating indexes by completing hands-on labs that present real-world scenarios.

15. When you're finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short test at the end. After passing the test, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

16. By completing this Skill Badge, you will have a working understanding of indexes in MongoDB, be familiar with best practices, and be equipped to apply effective indexing strategies to optimize performance for your specific use-case. Let's get started!
