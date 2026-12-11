---
title: "Common Aggregation Pipelines: $match, $group, $unwind, $project"
lesson_number: 2
skill: fundamentals-of-data-transformation
kind: video_script
word_count: 982
date_updated: 2025-02-27
learning_objectives:
  - "Understand the function of each stage in the $match, $unwind, $group, $project example pipeline and its purpose in the pipeline as a whole"
  - "Create a pipeline that makes use of $match, $group, and $project (end of badge lab)"
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/fundamentals-of-data-transformation
  lesson: https://learn.mongodb.com/learn/course/fundamentals-of-data-transformation/fundamentals-of-data-transformation/common-aggregation-pipelines-match-group-unwind-project
---

1. MongoDB’s Aggregation Framework provides many stages to query, process, and transform data. While you can use and combine stages as you like - there are several common pipelines you can use as blueprints to accomplish common tasks.

2. In this video, we'll walk you through one common aggregation pipeline sequence using the $match, $group, and $project stages. $match is used to filter for specific documents. The $group stage groups documents by a specified value. Finally, the $project stage is used so the pipeline returns only the fields we need.

3. Before we get into the pipeline, let's briefly introduce you to the dataset. We'll be working with data from an online bookstore app in a sales collection. We want to generate a report showing the total revenue generated from book sales for each genre of book during 2024. We can use this information to make informed decisions about inventory and marketing. We’ll use MongoDB’s Aggregation framework to accomplish this task. Let’s get started.

4. First, let’s look at an example document from the sales collection. As you can see, it contains documents which record all of the books sold to a specific customer on a particular date. The customer is recorded as an ObjectId which references our customers collection. Note that the books field is an array where each book in the array contains the genre and price.

5. We need to group all books sold by genre. To do this, we will use $match and $group stages. Since the genres are stored in an array, we also need an $unwind stage after the $match stage in our pipeline.

6. The $unwind stage deconstructs an array field from the input documents. $unwind outputs a document for each element of the array, effectively flattening the array.

7. By unwinding the books array, each book sold in every sales document will be represented by its own document in the output of this stage. This is crucial for setting up the next stage, where we group them by genre.

8. Let’s get started building our pipeline in MongoDB Compass. The Aggregation builder will help us visualize the documents as they are processed by each stage.

9. Since we want our report to aggregate data from the year 2024, the first thing we’ll do is ensure that we’re only working with sales documents from that year. To accomplish this, we’ll write a $match stage using the greater-than-or-equal-to and less-than operators to specify that the date should be on or after January 1st, 2024, and before January 1st, 2025.

10. As we discussed earlier, it’s usually best to place a $match stage at the beginning of a pipeline. Not only will you reduce the size of the data set being passed along to the next stage, but you can also make use of existing indexes to improve performance.

11. If you only ran the $match stage on your data, the pipeline would return all documents that have a date field with a value in the year 2024.

12. If we only wanted to do this, we could have used a find operation instead. However, we want to perform calculations and transform this data, so we’ll need to add more stages to our pipeline.

13. So, we have sales by year. Next, to track each book sold, we’ll need to $unwind the books array from each sales document so we can then group by genre.

14. Now that we’ve used unwind, we have one document for each book sold in 2024. The next step is grouping these documents by the genre and calculating how much revenue they generated!

15. We’ll do this by adding the $group stage to our pipeline, and specifying the group key as the genre of each book. Since the “genre” field is contained within the embedded “books” document, we'll use dot notation and specify our group key as “$books.genre”. We’ll also use the $sum operator to add up all of the sales for each book and create a field named “totalRevenue”. The totalRevenue field will show us how much revenue each genre has generated.

16. Now we have transformed our data from sales by customer to revenue by genre! We have one document for each “genre” that lists the total revenue for that genre. Now our output documents contain all of the information we need. But they could be a little cleaner and easier to read.

17. We can use the $project stage to exclude, include, rename, or even create new fields in our output documents to clean up the final dataset.

18. Let’s tidy things up by changing the group “_id” field name to “genre”, so it's easy for other stakeholders to understand what each document represents.

19. To do this, we’ll start by removing the group _id field by setting its value to 0. We’ll add a field called genre, and tell MongoDB to print the value of each group “_id” field in the new genre field. Finally we’ll be sure to include the totalRevenue field we calculated during the group stage, by setting its value to 1.

20. After running the aggregation pipeline, our output documents look like this. Now we can see the total revenue generated by each of the genres.

21. All right, let’s take a moment recap what we covered in this video:

22. In this video, we discussed the $match, $group, $project aggregation pipelinestage sequence, and created an example pipeline to illustrate how you can make use of these aggregation stages to transform your data and get exactly the information you need. We also made use of the $unwind stage, because the value we were using to group our documents was contained within an array.
