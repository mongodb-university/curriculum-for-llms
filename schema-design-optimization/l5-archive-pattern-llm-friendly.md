---
title: Archive Pattern
lesson_number: 5
skill: schema-design-optimization
kind: video_script
word_count: 535
date_updated: 2024-01-12
learning_objectives:
  - Define the Archive Pattern
  - Identify when to use the Archive Pattern
  - Implement the Archive Pattern
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/schema-design-optimization
  lesson: https://learn.mongodb.com/learn/course/schema-design-optimization/schema-design-optimization/optimize-your-schema?page=9
---

1. Our bookstore app keeps growing and the review feature is becoming very popular! As a result, we’re accumulating a lot of older reviews that don’t generate a lot of activity and are accessed infrequently.

2. It’s common to keep application data indefinitely, even when it is not actively used anymore. We need a strategy for storing inactive data so that it doesn’t impact performance. In this video, we’ll discuss the Archive Pattern, which helps move data that is no longer, or rarely used, outside of the main database to improve performance and potentially reduce primary storage requirements.

3. Apps may need to retain older data for a number of reasons including data compliance regulations. This can include data related to the banking and pharmaceutical industries, IoT measurements, or even old logs. But over time, that data can add up.

4. Active collections with a large number of inactive documents can impact performance for a number of reasons. For instance: Write operations must update all indexes on the affected collections And, Large indexes can waste memory.

5. Additionally, inactive documents take up space in your primary storage which is typically a high performance, and expensive, subsystem.

6. This is where the Archive pattern can help by moving the inactive documents out of the main database.

7. Let’s walk through the general steps we would take to apply this pattern to the reviews collection in our bookstore app.

8. We want to archive reviews that are not frequently used. To do this, we’ll archive book reviews that are more than a year old and haven’t received any votes from other users.

9. The simplest solution is to take a copy of the source document and write it to our archive. However, if the source document contains references, then recreating the entire document hierarchy could be challenging. For example: it could require queries from multiple systems. We could use the extended reference pattern to enhance our archive document with the referenced data. This way we can get everything we need from our archive document.

10. Our review document contains everything we need so could simply make a copy. However, we decided to extend the userId and productSKU references to include the name. This enhanced archive document simplifies queries.

11. Next, we need to select a storage solution for our data. The right solution will depend on your business needs. We highly recommend the use of the MongoDB Online Archive service if your application is running on an M10 or above Atlas Cluster. Online Archive allows you to easily automate data tiering and keep your data accessible.

12. After we’ve selected our storage solution, the final step in implementing the Archive Pattern would be to determine a schedule for archiving and deleting documents. We won’t walk through that step in this video, but remember, it’s better to archive and delete frequently to streamline the performance of your working set.

13. Let’s recap: The Archive Pattern helps us move data that is no longer or rarely used outside of the main database to keep your cluster operating at peak performance.

14. When properly applied, it can help us Reduce the costs of managing unused documents, Satisfy regulatory requirements, And improve performance and scalability.

15. That’s it for now. Until we meet again. Keep learning!
