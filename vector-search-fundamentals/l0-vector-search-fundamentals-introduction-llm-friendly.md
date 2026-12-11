---
title: "Introduction"
lesson_number: 0
skill: vector-search-fundamentals
kind: video_script
word_count: 568
date_updated: 2025-02-12
learning_objectives:
  - "Understand Semantic Search. Know how and when to use semantic search to capture the meaning and context behind a query and to improve the relevance of results."
  - "Store Embeddings for Your Data. Capture the meaning and context behind your data by generating embeddings and storing them in MongoDB."
  - "Perform a Vector Search. Implement vector search in your application to retrieve semantically similar data and improve the relevance of the results."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-fundamentals
---

1. Welcome! For this skill, we’ll learn how to use Atlas Vector Search to add semantic search to an application. My name is `instructor_name`. I'm a `instructor_role` at MongoDB. Sarah and I will be your guides through this skill badge.

2. Have you ever tried looking for a movie but can’t think of the title? Perhaps you only remember some vague details about the movie.

3. For instance, the movie that I'm thinking of “has aliens that come to earth in search of resources”.

4. This will often lead you to searching the web for phrases like “alien invasion movies” using search engines with a keyword match. Sometimes you'll get lucky and find the movie you're looking for. But you may have to search through hundreds of alien movies to find the right one.

5. What if there was a better way of doing this? Like describing to the search engine the parts of the movie you remember so it returns results related to that description.

6. With Atlas Vector Search we can do this! We can leverage AI to create a search engine that extracts the meaning of a query and returns related results. Because this search focuses on the meaning of the words, rather than matching keywords, we call this a semantic search.

7. We’ll use Atlas Vector Search to create a semantic search feature for a movie catalog application.

8. We’ll use movie data from the movies collection in the sample_mflix database, where each document has information about a movie. For our purposes, we'll focus on the title and plot field. We'll generate embeddings for the plot field so we can later perform a semantic search. This will allow users to search based on the semantic meaning in movie descriptions! Don't worry if these terms are new to you - we'll cover everything you need to know as you build your skills.

9. Before we start building our app, we'll make sure you understand how vector search works behind the scenes. This knowledge will enable you to assess how your app is performing and to understand the levers you can pull to make adjustments.

10. But first, we’ll learn about vectors and dimensions.

11. After that, we’ll generate vectors for our data using an embedding model.

12. Once that's complete, we’ll explore how vectors are indexed using Hierarchical Navigable Small World graphs and searched using a nearest neighbor algorithm.

13. Then, we’ll create an Atlas Search index using the vector field type.

14. Armed with our new index, we’ll learn how to query data using the $vectorSearch stage in the aggregation framework.

15. After completing this, you'll be able to implement a semantic search feature in your application using Atlas Vector Search.

16. You'll also have plenty of opportunities to practice what you learned by completing labs that present real-world scenarios. This way, you'll build your knowledge and get comfortable with the software at the same time.

17. When you’re finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the skill check at the end. After passing it, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills!

18. By completing this Skill Badge, you'll know how to leverage vector search in your application. Let's get started!
