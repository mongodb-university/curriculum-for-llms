---
title: Data Modeling Considerations for Sharding
lesson_number: 7
skill: schema-design-optimization
kind: video_script
word_count: 845
date_updated: 2025-01-30
learning_objectives:
  - Describe how schema design choices can impact query performance in sharded clusters.
  - Identify how schema design patterns, like the subset pattern, can improve performance in sharded clusters by keeping data together that is accessed together
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/schema-design-optimization
  lesson: https://learn.mongodb.com/learn/course/schema-design-optimization/schema-design-optimization/scale-your-data-model?page=2
---

1. While one data model may work for data stored in a single replica set, the same model may cause issues when migrated to a sharded cluster. As your business scales your operations to include sharded deployments, it's important to understand how to adapt your schema to this change to ensure performance and scalability.

2. In this lesson, we’ll discuss some data modeling considerations you should make when scaling horizontally. Then, we’ll walk you through a scenario that demonstrates how impactful schema design patterns can be in sharded environments.

3. MongoDB's golden rule, that data that is accessed together should be stored together,is especially important when working with sharded clusters. This is because data that is stored together could be living in different shards.

4. The more efficiently we can route and retrieve our most important queries in a distributed system, the better performance will be.

5. We can use data modeling and schema design patterns to help us store data together that is accessed together even when documents for one or multiple collections are spread across multiple shards. Ultimately, the best schema design for your use case will depend entirely on the needs of your business and application.

6. Let’s take a look at a real-world scenario to learn more about how schema design patterns can be applied to horizontal scaling.

7. In this scenario, an e-commerce platform that specializes in electronics and consumer gadgets is growing rapidly.

8. With the current schema design, we have a product collection that stores essential details like names, categories, and prices, while reviews are maintained as a separate collection, each referencing its associated product via a product_id field.

9. As our eCommerce platform gains popularity, we’ve seen a big increase in product listings and customers are leaving more and more reviews. Consequently, both the products and reviews collections are growing rapidly, exceeding the capacity of a single replica set and horizontal scaling seems like the best solution.

10. Now that we plan to take advantage of MongoDB’s native sharding capabilities to address the document growth in both collections, we are reviewing key workloads and re-evaluating the data model as part of the schema lifecycle management.

11. One of those key workloads includes retrieving all products in a specific category and displaying them with their five most recent reviews. Originally, this was achieved with the aggregation framework using a $lookup stage. $lookup can be used for sharded collections as long as we are running a MongoDB version later than 5.1. Since the business is running version 8.0, we *could* keep the original pipeline for this workload.

12. But don't forget that data modeling is key to optimizing performance and $lookup is not a magic tool for every use case. In our scenario, we tried to keep the pipeline when we introduced sharding and we got the results we expected *but* our tests showed that the latency for this query is no longer ideal.

13. This is because reviews and products are stored in separate collections, each of which are distributed with its own shard key.

14. The data may not be colocated on the same shard, meaning that a product document from one shard could have reviews stored in a different shard. So retrieving the product with the top 5 reviews will probably require cross-shard data movement.

15. Data modeling is key to making the most of all the features offered by MongoDB.

16. With the subset pattern, we can embed the most frequently accessed or relevant subset of data within the main document, and store less frequently accessed data in a separate collection with a reference to the parent document.

17. In this case, introducing the subset pattern to store a subset of recent reviews in the product document will improve performance and simplify queries in our workload. Let’s take a look at how we can update schema.

18. Now a product document stores a subset of reviews. There is no change to the reviews schema and all review documents are still stored in a separate collection.

19. In many cases adjusting our data model will also simplify some of our queries. Let’s look at how the original query will change.

20. Now, instead of using aggregation with the $lookup stage, we can retrieve all products in a specific category, including the subset of recent reviews, with this query! In addition to simplifying the original query, performance will improve because we now only need to query a single collection to retrieve the information. In this case, we can also use an index on the category field to support the query, but in other cases we may be able to use the shard key and index to improve performance as well.

21. All we need to do next is to figure out a strategy for updating the subset of reviews to keep them up to date.

22. Great job! Not only did we improve performance by using the subset pattern to ensure that data that is accessed together is stored together, but we also simplified our queries.

23. Let’s briefly recap what we covered in this lesson: First, we learned that the golden rule, data that is accessed together should be stored together, also applies to sharded environments. We can use data modeling and schema design patterns to store data together that is accessed together.

24. Finally, we walked through a real-world business scenario to demonstrate how the subset pattern could be applied in that case to store frequently accessed data together, improve performance, and simplify queries in a sharded environment.

25. This isn’t an exhaustive list of data modeling techniques for sharded environments - there are other strategies that you can try! Make sure to visit MongoDB’s documentation to learn more about horizontal scaling and data modeling solutions.

---

## Visuals

1. Talking head
2. Talking head w/ sidebar
   - Data Modeling Considerations for Horizontal Scaling
   - Real-world Scenario
3. Talking head
4. Slides
5. Talking head w/ icon
6. Talking head
7. Talking head w/ icon
8. Talking head w/ slides
9. Talking head w/ icon
10. Talking head w/ icon
11. Slides
12. Talking head w/ icon
13. Slides
14. Slides
15. Talking head
16. Talking head w/ sidebar
    - Subset Pattern
    - Embed subset of data within parent document
    - Store less frequently accessed data in separate collection
17. Talking head w/ sidebar
    - Subset Pattern
    - Store a subset of reviews in a product document
    - Improve performance
    - Simplify queries
18. Slides
19. Talking head
20. Slides
21. Talking head w/ icon
22. Talking head
23. Talking head w/ sidebar
    - Data that is accessed together should be stored together
    - Use data modeling and schema design patterns to store data together
24. Talking head w/ sidebar
    - Use Subset Pattern to:
    - Store frequently accessed data together
    - Improve performance
    - Simplify queries
25. Talking head
