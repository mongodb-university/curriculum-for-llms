---
title: "Introduction"
lesson_number: 0
skill: fundamentals-of-data-transformation
kind: video_script
word_count: 515
date_updated: 2025-03-03
learning_objectives:
  - "Define aggregation. Understand how the aggregation framework works in MongoDB, including its purpose, benefits, and common aggregation patterns."
  - "Understand Aggregation Stage Ordering. Learn how the order of aggregation stages impacts performance and results, and apply best practices for efficient pipeline structuring"
  - "Build an Aggregation Pipeline. Learn how to build and optimize aggregation pipelines to efficiently process, transform, and manipulate data using various pipeline stages."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/fundamentals-of-data-transformation
---

1. Welcome! We're excited to help you learn how to process, transform, and analyze your data by using aggregation pipelines in MongoDB!

2. My name is `instructor_name`, I'm a `instructor_title` at MongoDB and I'll be your guide as you learn this skill.

3. The MongoDB Aggregation Framework is a powerful set of tools and operations that allow you to process and analyze data stored in MongoDB collections. It enables various data manipulations and transformations through a pipeline of stages, each performing a specific operation on the data and passing the results to the next stage.

4. You may already be familiar with this concept from Linux, where pipelines allow you to process streams of text data with a series of command-line utilities. Similarly, MongoDB's Aggregation Pipelines enable you to process streams of data using a series of stages that can filter, project, group, sort, and transform data directly within the database.

5. To learn about this skill, we'll start with an introduction to MongoDB's aggregation framework. We'll discuss common aggregation stages and how they process data within a pipeline. Here, we'll talk about why the order of stages in your pipeline is important, as it can have a big impact on overall performance.

6. After that, we'll explore some common pipeline stage sequences. These are common combinations of stages used to process data. You can use these as a starting point and modify them to fit your data and business goals.

7. Our first common stage sequence is $match, $group, and $project. This is used to filter data, group it into categories and compute new fields, and finally return only the fields you want.

8. After that we'll introduce two new pipeline stages in another common stage sequence: $match, $group, $sort, and $limit.

9. Here, you can filter data, group it into a category and compute additional fields, then sort the results and limit them for a crystal clear picture of the results.

10. The final common pipeline stage sequence we'll cover is $lookup and $set.

11. If you have experience with SQL, you have surely performed a SQL join to combine data from multiple tables. The $lookup stage can help us do just that. While in many instances in MongoDB, we can avoid performing a $lookup operation by embedding a one to many relationship within a single record, sometimes using $lookup is necessary.

12. Finally, we'll talk about how you can assess the performance of your aggregation pipelines using explain plans.

13. Once you're done, you'll have opportunities to practice building your own pipelines by completing hands-on labs that present real world scenarios.

14. When you're finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short test at the end. After passing the test, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

15. By completing this Skill Badge, you'll know how to transform your data using MongoDB's aggregation framework. Let's get started!
