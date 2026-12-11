---
title: "Creating an Atlas Search Index: Mappings"
lesson_number: 3
skill: search-fundamentals
kind: video_script
word_count: 880
date_updated: 2025-06-26
learning_objectives:
  - Identify when to use dynamic mappings
  - Create a search index with dynamic mapping
  - Identify when to use static mappings
  - Create a search index with static mapping
  - Create a search index which includes both dynamic and static mappings
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/search-fundamentals/search-fundamentals/creating-an-atlas-search-index-mappings?page=1
---

1. We know that Atlas Search indexes are the magic ingredient that transform your MongoDB data into instantly searchable, ranked results.

2. So, when we are implementing Atlas Search, we must build the Search index that will be used by our Search queries.

3. In this video, we'll continue to build an example application for a movie streaming platform called mFlix. Specifically, we will begin to build the Search index for feature one. During this build process, you'll learn the difference between dynamic and static mappings. You'll also learn how and when to use the appropriate mappings for your search indexes.

4. Let's quickly review what we know about the first movie search feature that we're working on. This feature will allow users to search the movies database for movies matching key words in the title and plot description. They'll also be able to specify a date range for the movie release.

5. Remember, we already determined that we'll need to index the title, plot, and released fields for this feature. So, now let's take that information and start to actually build the index.

6. First, we will create a name for our search index. Let's use the createSearchIndex method in the MongoDB shell and name our index - titlePlotReleasedIndex. Note that when we use this method, there is an optional type field that allows us to choose between search or vector search. This option defaults to Search, so we don't need to include it in this index definition.

7. Next, we will begin to define our Search index. While there are several optional settings we won't use in this example, it's worth noting an important one - defining analyzers. Analyzers are tools that break down your data and search terms into individual words or "tokens." How your data is tokenized directly impacts your search results, so this is a crucial setting. In our case, we'll simply use the default standard analyzer, which means we don't need to specifically include it in our index definition. Now, let's focus on the dynamic option under mappings.

8. When creating a search index, we need to define which fields to index. This is known as a field mapping and we have two options: dynamic or static.

9. First, let's take a look at dynamic mappings. When we create an index with dynamic mappings, we index every field in the document that has a supported data type. More on supported data types later.

10. Dynamic mappings are great for datasets that have unknown or frequently changing fields, like social media or IoT sensor data sets. They're also useful when experimenting with Atlas Search so that you don't have to constantly update your search index depending on the query.

11. However, this flexibility and power comes at a cost. Dynamic mappings have increased size and performance impacts compared to static mappings.

12. To see this in action, let's apply dynamic mappings to our mFlix app by setting the dynamic option to true.

13. Now, each field in the movie collection document will be indexed. This means that we can create a search query for any of these fields. Remember mongot? It keeps a watchful eye on any changes, so even if we were to add a new field for movie producers, it would be indexed automatically.

14. In addition to dynamic mappings, there are static mappings. Static mappings index specific fields instead of the entire document. We can reduce the size of our search indexes by using static mappings because they usually take up significantly less storage than a dynamically mapped index.

15. Moreover, because static mappings are focused on a known document structure they can avoid the computational overhead of scanning the entire document when changes are detected. Therefore, static mappings can improve performance when the index needs to be updated.

16. Static mappings are ideal if we know the exact shape of our documents and do not anticipate the fields to change.

17. Let's return to the movie document. We know that we will just be using the title, plot, and released fields for our keyword-movie search feature. Instead of creating a dynamic mapping to index the entire document, we will create a static mapping on just those three fields by setting dynamic to false.

18. Since we are now using a static mapping, we can only create search queries on the title, plot, and released fields when using this index.

19. While it's outside of the scope of our demo, it's important to know that you can use both dynamic and static mappings in a single index. To learn how, check out MongoDB's documentation.

20. Great job! We'll fill in the data types for each field and finish creating our index in the next lesson.

21. Let's quickly recap what we covered in this video: We began to build the Search index for feature one of the mFlix movie streaming app.

22. You learned that dynamic mappings index all fields in a document as long as the fields contain a supported data type.

23. Use dynamic mappings if you don't know the shape of your documents or anticipate them to change. Importantly, though, is that dynamic mappings can impact performance of your app.

24. You also learned that static mappings index specific fields instead of the entire document.

25. Use Static mappings if you know the exact shape of our documents and do not anticipate the fields to change.
