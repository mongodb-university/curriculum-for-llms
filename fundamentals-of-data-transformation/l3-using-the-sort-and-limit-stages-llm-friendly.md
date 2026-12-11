---
title: "Using the $sort and $limit stages"
lesson_number: 3
skill: fundamentals-of-data-transformation
kind: video_script
word_count: 779
date_updated: 2025-02-27
learning_objectives:
  - "Understand the function of each stage in the $match, $sort, $limit example pipeline, and its purpose in the pipeline as a whole"
  - "Create a pipeline that makes use of $match, $sort, and $limit (end of badge lab)"
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/fundamentals-of-data-transformation
  lesson: https://learn.mongodb.com/learn/course/fundamentals-of-data-transformation/fundamentals-of-data-transformation/using-sort-and-limit-stages
---

1. Picture this: you work for a company with an online store, and need to quickly and easily see the ten most recent reviews for the products you sell. How can you use MongoDB’s aggregation framework to do this?

2. In this video, we’ll use the $sort and $limit stages to help you focus on just the data you need.

3. Before we begin, let’s briefly review the $sort and $limit stages.

4. The $sort stage orders the documents in the pipeline based on a specified field or fields. These fields can be in ascending or descending order.

5. The $limit stage restricts the number of documents passed to the next stage or final output to whatever number we specify. This stage is especially helpful when it appears after a sort stage. Whenever possible, MongoDB’s query optimizer will combine the two stages so fewer documents are sorted. This keeps operations out of memory and improves performance.

6. We’ll demonstrate how these stages work in a simple example. We’ll be working with data from an online bookstore app and focusing on the reviews collection. This collection contains fields for customer reviews and ratings of books. We want to figure out which books have the highest average ratings based on reviews from 2017 to today. Let’s use MongoDB’s Aggregation framework to do this.

7. First, let’s look at a document from the reviews collection. A review document contains references to a book_id from a books collection and a customer_id in a customers collection. It also contains a title, rating, the review text, and a timestamp. We will be working with the book_id, rating, and timestamp fields in our example.

8. We’ll use a match stage to filter for reviews created after 2017. Then, we’ll use the $group stage to group documents by book_id because a book will likely have more than one review document associated with it. When we group all reviews for one book together, we can calculate the average rating for each book using the average operator. Finally, we’ll use the $sort stage to output these documents in order from highest to lowest value of the “averageReview” field. We’ll use the $limit stage to limit the number of output documents to 10 so we only see the top 10 books by customer rating.

9. Remember, when we use $sort with $limit, MongoDB’s query optimizer will combine the two stages when possible to improve performance. In our example, MongoDB will only keep track of 10 documents while sorting instead of dealing with potentially thousands or millions of documents in memory.

10. Let’s get started building our pipeline in MongoDB Compass. The Aggregation builder will help us visualize the documents as they are processed by each stage.

11. We’ll start with a $match stage on the timestamp field that uses the greater-than operator to find all reviews that were left after 2017.

12. Next, we need to group reviews together by book_id. We add a new field called averageRating. The value of this new field will be the average customer rating which we calculate using the `average` operator on the rating field. The result is one document for each book_id that contains the average rating for that book.

13. So we have the average rating for each book. Now we need to find the top ten books by customer rating.

14. First, we need to sort the input documents by the averageRating field in descending order. In the output, the documents with the highest average score will appear first.

15. Then, we use the limit stage so that the output only contains 10 documents with the highest average rating. Excellent! When we run this pipeline we will have the book_ids for the ten books with the highest average rating!

16. If we wish, next steps could be to use the book_id with the $lookup stage to retrieve the related book details from the books collection for further analysis. Check out the lesson on $lookup to learn more about how to accomplish this.

17. Nice work! Let’s recap what we covered in this lesson: The $sort stage orders the documents in the pipeline based on a specified field or fields in either ascending or descending order.

18. The $limit stage restricts the number of documents passed to the next stage or final output to whatever number we specify.

19. When we use $sort with $limit, MongoDB’s query optimizer will coalesce or combine the two stages whenever possible to improve performance.

20. Finally, we walked through an example where we used $sort and $limit to find the 10 books with the highest average user rating.

21. Great work, see you in the next video!
