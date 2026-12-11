---
title: Introduction
lesson_number: 0
skill: search-fundamentals
kind: video_script
word_count: 576
date_updated: 2025-06-02
learning_objectives:
  - Understand Lexical Search. Explain how lexical search works in MongoDB.
  - Implement Efficient Search Indexing Strategies. Create and optimize search indexes using MongoDB Search, use the correct index types and configurations to improve query performance.
  - Construct and Execute Search Queries. Build, structure, and execute search queries using the $search aggregation pipeline stage, including filters, faceting, and sorting for optimized search results.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
---

1. Welcome to this course on Atlas Search Fundamentals. My name is `instructor_name` and I'm a `instructor_role` at MongoDB.

2. Most of us have encountered that frustrating moment when we type into a search box and get zero results, even though we know the content exists somewhere.

3. When users can't locate what they're seeking within those crucial first few seconds, they abandon the experience entirely—often never to return. For search to truly serve as the critical bridge connecting users to the products and information they need, it must be accurate and deliver relevant results quickly.

4. Effective search features increase conversion rates, user satisfaction, and engagement time. For e-commerce sites, this means higher sales or for content platforms, it means users consume more content and return more frequently.

5. Developers commonly face significant challenges when implementing search features. They often need to build and maintain custom search infrastructure or manage separate search services, which adds a heavy burden of complexity.

6. MongoDB's Atlas Search significantly reduces the complexity of implementing sophisticated search capabilities by allowing teams to integrate them directly into their existing MongoDB workflows.

7. Atlas Search is a form of lexical search, which analyzes and tokenizes text to match user queries against indexed terms, delivering precise and efficient search functionality that can be customized for your specific application needs.

8. In this skill, we'll show you how you can use Atlas Search to build search experiences directly within your application – all without managing a separate search infrastructure alongside your MongoDB database.

9. We'll start by introducing you to Atlas Search so that you understand how it works. We'll discuss search indexes, search queries, and look at how they work together to deliver fast, relevant results that transform basic database lookups into intelligent, user-friendly search experiences.

10. Next, we'll introduce you to the real-world scenario that we'll use as a demo throughout this skill: a movie streaming platform called mFlix that needs to transform their basic catalog browsing into an intuitive search experience that helps users quickly discover films they'll actually want to watch.

11. We'll begin by strategically planning our Atlas Search implementation for this example, clearly defining the search experience we want to deliver to our users. Here, we'll introduce you to a framework that you can adapt and apply when planning Atlas Search integration in your own applications.

12. We'll start by building a Search Index for our Search feature. We'll discuss the difference between dynamic and static mappings and show you how to decide which to use. You'll also learn about the different data types available for search indexes.

13. Then, we'll show you how to use MongoDB's aggregation framework to create a Search query that uses the Search Index that we created.

14. Finally, we'll explore how to use facets when using Atlas Search to group and filter search results based on specific categories or attributes.

15. Once you're done, you'll have opportunities to practice creating indexes by completing hands-on labs that present real-world scenarios.

16. When you're finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short test at the end. After passing the test, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

17. By completing this Skill Badge, you will have a working understanding of Search Fundamentals in MongoDB. Let's get started!
