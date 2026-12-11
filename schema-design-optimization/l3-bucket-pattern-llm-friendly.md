---
title: Bucket Pattern
lesson_number: 3
skill: schema-design-optimization
kind: video_script
word_count: 712
date_updated: 2024-01-09
learning_objectives:
  - Define Bucket Pattern
  - Identify when to use the Bucket Pattern
  - Implement the Bucket Pattern
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/schema-design-optimization
  lesson: https://learn.mongodb.com/learn/course/schema-design-optimization/schema-design-optimization/optimize-your-schema?page=5
---

1. As the popularity of our bookstore skyrockets, we decide to track user views per book to learn more about the behavior of our online customers.

2. We want to model the relationship between a book and user views as one to many, but we expect the number of user views to be very large in some cases. Modeling these kinds of relationships with high-cardinality can be tricky. Embedding is not always a good solution here since it will result in very large documents and unbounded arrays. We may want to reference this data to avoid these pitfalls; however, referencing may lead to poor performance due to large indexes and potentially increased query complexity.

3. In this video, we’ll discuss the Bucket Pattern, an approach that helps when neither pure referencing or embedding is a great choice.

4. The Bucket Pattern helps us group individual pieces of information into buckets so that document size is more predictable and optimized for our system.

5. In today's Internet of Things world, the sensors generate a never ending stream of small readings. Take for instance, a wearable like a fitness band. The sensor readings from this device are time series data. The bucket pattern is often used to handle sensor data effectively. We could store each sensor reading as a separate document but if we bucket the data in some meaningful way we can make it easier to organize and access.

6. It is common to use the Bucket Pattern together with the Computed Pattern to store precomputed statistics in the buckets. This further improves performance and data access.

7. When used properly the Bucket Pattern, can help us: Keep document size predictable. Read only data that we need. Reduce the overall number of documents in a collection. Improve Index Performance

8. Let’s look at the Bucket Pattern in action. We’ll apply the pattern to track user’s views per book in our bookstore application. When a user views one of our books we want to capture the book_id, timestamp, and user_id.

9. But before we begin, we must understand how the data will be queried so that we can decide how granular our bucket should be.

10. Our most important queries need to compute monthly values, so we will group monthly views per book in buckets and store them in the views collection.

11. Now let’s apply this pattern to our bookstore app. First, we need to include a field to identify the buckets. In our bookstore application we are looking for monthly views per book so we will use a bucket id containing a month field with a timestamp and a book id field. Next, we need to add an array to the bucket document. We will call it views because it will contain the incoming information for the user's views. User view data includes timestamp and user_id.

12. We should avoid creating an unbounded array in each bucket document or we could end up with millions of views each month. To help us avoid that pitfall we could use a Schema validation tool. We can also add logic to our application to specify a threshold for the number of views per bucket document so that whenever a bucket document reaches that threshold, a new bucket document will be created. While we won’t model either strategy here, both will help us ensure that bucket documents have a predictable size.

13. Once we’ve implemented the pattern, we can easily analyze our data. For example, we can query the views collection to calculate the number of monthly views for a particular book. We use a simple find command with a filter by book_id and month and a projection using the size operator to count the number of views for a particular book in the specified month. We could instead apply the computed pattern to our view documents and have a set of pre-computed fields for commonly used application statics.

14. Great work! Let’s recap what we have covered in this video: The Bucket Pattern is a good alternative to fully embedding or referencing when modeling one to many relationships with high cardinality.

15. We implement this pattern by first considering how data will be queried And then choosing a level of granularity Finally we group large amounts of data into predictably sized buckets. Great job! See you in the next lesson!
