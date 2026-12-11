---
title: "Introduction"
lesson_number: 0
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 371
date_updated: 2025-05-21
learning_objectives:
  - Use monitoring tools for MongoDB. List, describe, and use some of MongoDB's built-in monitoring tools.
  - Use performance metrics. Interpret key hardware performance metrics such as CPU usage, memory consumption, and query execution times.
  - Configure alerting mechanisms for alerting best practices. Set up alerts based on performance thresholds to capture critical events and proactively manage database health.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
---

1. Hello! Welcome to this skill on mongoDB Monitoring Tools. My name is `instructor_name`. I’m a `instructor_role` at MongoDB, and I’ll be your guide as you learn this skill.

2. In this skill, you’ll learn to identify key metrics that give us a real-time pulse on what's happening. One benefit of understanding key metrics is that it helps to keep query response times as performant as possible.

3. And to tie it all together, we'll outline the core elements of a good monitoring strategy: what metrics to track, how to set up alerts for when things go sideways, and what our response plan should look like.

4. From there, we'll learn how to use the MongoDB Atlas Metrics and Real-Time panel to actively monitor query specific metrics, as well as our server resources that have an impact on our query performance.

5. Next, we'll explore how to use Atlas Query Insights to dig into our underperforming queries.

6. Then, we will take a step back from the application level metrics and look at things from the cluster level by using command-line tools like `mongostat` and `mongotop` to monitor MongoDB. These tools provide a different perspective, showing us the activity across all databases and collections.

7. After that, we'll get familiar with higher level MongoDB commands like `db.serverStatus()`, `db.stats()`, and `db.collStats()`. These commands give us a wealth of information about server operations, database health, and collection specifics.

8. Next, we'll put it all together by learning how to set up alerts in Atlas. Finally, we’ll discuss proactive strategies like smart indexing to optimize query performance from the get-go and how to effectively identify and handle those pesky outliers in query behavior.

9. Once you're done, you'll have opportunities to practice creating indexes by completing hands-on labs that present real-world scenarios.

10. When you’re finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short test at the end. After passing the test, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

11. By completing this Skill Badge, you will have a working understanding of monitoring tools in MongoDB. Let's get started!
