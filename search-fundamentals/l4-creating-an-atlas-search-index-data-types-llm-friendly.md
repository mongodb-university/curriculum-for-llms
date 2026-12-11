---
title: "Creating an Atlas Search Index: Data Types"
lesson_number: 4
skill: search-fundamentals
kind: video_script
word_count: 1012
date_updated: 2025-06-26
learning_objectives:
  - Create a search index with a mapping that uses multiple data types
  - Identify data types supported by Atlas Search
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/search-fundamentals/search-fundamentals/creating-an-atlas-search-index-data-types?page=1
---

1. Now, to ensure Atlas Search correctly interprets, stores, and optimizes that data for lightning-fast queries, we must understand how it leverages data types.

2. Let's dive into this crucial next step in building your powerful search index

3. In this video, we'll cover data types that are supported by Atlas Search and define what index types to use in a Search index.

4. Let's quickly review where we are in the process of building the keyword-movie search feature for mflix, our movie streaming platform. After defining the mappings in the search index as static, we listed the fields that we want to index. Let's focus on the mappings document. We will now need to supply a value for the data type for each field that we want to index.

5. The data type dictates how the field is indexed, searched, and matched during query execution and ensures that operations such as filtering, scoring, and sorting behave as expected.

6. Depending on whether you use dynamic or static mappings, Atlas Search supports different data types.

7. Since we are using static mappings for this feature, let's start by looking at some of the options supported by MongoDB for static mappings.

8. To begin with, Atlas Search supports common data types such as Strings Numbers Booleans And dates

9. MongoDB also supports other data types for static mappings, including: Arrays objectId document And embeddedDocuments. Let's explore these data types to get a better sense of what they do.

10. First, let's talk about Arrays. Arrays can hold all sorts of data types—like strings, dates, unique IDs, or numbers. Here's the trick: instead of indexing the array itself, Atlas Search indexes the individual items within the array based on their specific data type.

11. For example, imagine our directors field is an array of strings with "Lana Wachowski", "Lilly Wachowski". In the index definition, we simply tell Atlas Search to treat the directors field as a string type, and it handles indexing each name.

12. But what if an array contains different types of data?

13. For instance, if our directors array had both names and unique IDs mixed together? No problem! Atlas Search can handle that. We'd define the directors field as an array that holds both objectId and string types. Now, you can search using either a director's name or their ObjectId!

14. And this flexibility isn't just for arrays, you can assign multiple data types to other fields too.

15. Next up is the ObjectId data type. When you want to make a field that holds unique MongoDB IDs searchable, you must specifically assign it the objectId data type in your index definition.

16. What if the field you want to search on is a subdocument? A subdocument is basically a document embedded inside another document.

17. For instance, think of an "awards" field that's a subdocument holding details like wins and nominations for a movie. This awards field is a perfect candidate for the document data type.

18. When you define awards as a document type in your index, Atlas Search treats it as a single unit, allowing you to search within its contents. You even have the flexibility to index all fields dynamically or specific fields inside that subdocument, like just the wins count.

19. It is important to note that the document data type cannot be used for fields that hold an array of subdocuments. Let's look at an example.

20. For the sake of this demonstration, if a released field is actually an array where each item is a subdocument detailing release dates for different countries, in the index definition, you'd use the embeddedDocuments data type instead.

21. Similar to the document type, embeddedDocuments allows you to either automatically index all supported fields within those subdocuments with dynamic mappings or choose to static mappings to index a few individual fields.

22. Keep in mind that Atlas Search indexes embedded documents separately from their parent documents. This means that using embeddedDocuments can significantly increase the number of documents in your index which can impact performance.

23. You may be wondering about data types when using dynamic mapping. While you don't need to explicitly declare data types when using dynamic mappings, it's important to note that MongoDB supports the following data types: Strings Numbers Booleans Arrays objectId Date And documents And more will likely be added in the future.

24. Check out the MongoDB documentation for a full list of data types that you can use with static mappings and considerations you should make for each type.

25. Now that we know more about supported data types, let's finish the Search index for our keyword-movie feature by adding data types.

26. In the planning phase when we looked at a sample movie document, we identified the data types for plot and title as strings and released as a date type. Now, we can add these types to our index definition.

27. And now the Search index for our feature is complete! When we run the createSearchIndex command in the shell, the name of the index should be returned. In distributed deployments, such as replica sets or sharded clusters, there may be a brief delay before the search index is consistent across all nodes due to eventual consistency. Once the index is fully propagated, it will be available for $search queries from all nodes.

28. It's also worth noting that while MongoDB allows for polymorphic data, Search indexes will only include documents with the field value data types specified when the index was created.

29. For example, if we try to insert a document with a field value data type differing from the one specified in the search index, that particular document won't be included in the index.

30. Nice work! Let's recap what we covered in this video: Data types dictate how the field is indexed, searched, and matched during query execution. We must use supported data types for Search to work as expected.

31. You also learned that data type support in Atlas Search can vary depending on whether you are using dynamic or static mappings.

32. You learned that we can assign a field multiple data types when defining a search index.

33. Finally, we finished and created the Search index for feature one of our mFlix streaming app.
