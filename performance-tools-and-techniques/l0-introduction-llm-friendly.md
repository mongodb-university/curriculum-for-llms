---
title: Introduction
lesson_number: 0
skill: performance-tools-and-techniques
kind: video_script
word_count: 397
date_updated: 2025-06-04
learning_objectives:
  - Use tuning techniques including profiling, slow query analysis, and system monitoring - Analyze query performance and identify slow operations using MongoDB’s profiling and monitoring tools.
  - Optimize indexes - Apply indexing strategies to improve query performance and reduce latency.
  - Optimize cache utilization - Configure MongoDB's caching mechanisms to enhance read efficiency and reduce database load.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/performance-tools-and-techniques
---

1. Consider, if you will, a digital realm. A place where the swift current of data once flowed freely, now reduced to a sluggish trickle. Your application, a once-vibrant tapestry of interaction, now unraveling thread by painful thread. Users, once content, now adrift in a sea of digital dismay, their patience worn thin by the agonizing creep of slow page loads. Is it poorly structured queries? Or are we lacking the resources necessary to keep our users out of

2. …the Loading Zone? Hello, my name is `instructor_name`, a `instructor_role` at MongoDB.

3. Welcome to this skill on Performance Tools for MongoDB. Here, we’ll explore the powerful performance tools available in MongoDB to tackle these challenges head-on and restore application responsiveness.

4. First, we'll look at the tools for Profiling our MongoDB databases, including the Query Profiler in Atlas and the Database Profiler for self-managed instances. We'll discuss the purpose of profiling in performance analysis, as well as how these tools can help us find problematic operations.

5. Then, we will look at how we can leverage tools to analyze our slow queries to determine the best path towards optimization.

6. We'll define what constitutes a slow query and learn how to analyze them using command-line tools with MongoDB log files, as well as the explain command in MongoDB shell.

7. We'll then look at how system resources like CPU, memory, disk I/O, and network bandwidth affect database performance, and identify resource bottlenecks that impact query performance.

8. We'll analyze performance metrics at the namespace level using Atlas Query Insights, explore the range of available metrics on the Atlas Cluster Metrics page, and look at the Atlas Real-Time Monitoring panel to monitor real-time changes.

9. We'll also learn how to monitor our system using mongotop and mongostat to see how different collections impact our database performance, and gain broader hardware insights by using btop to monitor our CPU and memory usage.

10. Finally, we'll go over the role that indexes play in query performance and how we can add or optimize our indexes using the Atlas Performance Advisor as well as using the MongoDB shell to create, modify, and remove indexes.

11. You'll have plenty of opportunities to practice what you learned by completing labs that present real-world scenarios.

12. When you’re finished, you'll be ready to put your new skills to the test! To earn your badge, complete all the related content, and then take the short skill check at the end. After passing it, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

13. By completing this Skill Badge, you'll have a basic understanding of how the various performance tools in MongoDB work together to help us keep our system running efficiently.  Let's get started.
