---
title: Introduction to Atlas Search
lesson_number: 1
skill: search-fundamentals
kind: video_script
word_count: 1173
date_updated: 2025-06-20
learning_objectives:
  - Define Atlas Search
  - Identify basic steps involved in using Atlas Search (creating a search index, creating a search query)
  - Identify Atlas Search use cases
  - Identify the fundamentals of the Atlas Search ranking system
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/search-fundamentals/search-fundamentals/introduction-to-atlas-search
---

1. Ever felt the frustration of a search that just doesn't *get* what you're looking for? MongoDB Atlas Search is a lexical search service that allows you to create sophisticated search experiences without managing separate infrastructure.

2. But to fully leverage the capabilities of Atlas Search, we first need to understand how it works!

3. In this video, we'll explore what Atlas Search is, provide an overview of how it works under the hood, and examine some key use cases. Let's get started!

4. Atlas Search is most useful for scenarios where users need to find relevant information quickly through keyword search. Some common use-cases include e-commerce product discovery, content management systems, knowledge bases, and any application where traditional exact-match database queries fall short of delivering intuitive search experiences.

5. To understand why it's useful in these scenarios, let's look at an example. Imagine we're working on a recipe app and we want to allow users to search for different foods and recipes.

6. We could use find with regex to query the database for matching documents. For example, we can look up "pasta" using this query and we'll find documents that contain the word pasta, like this one, "prosciutto and parmigiana pasta". However, with this regex query, we have to scan all characters in the name field, which can be very inefficient with large datasets. Additionally, these types of queries don't support advanced search features that users expect from modern applications, like autocomplete or fuzzy search.

7. But with MongoDB Atlas Search, we can create a Search index, which will provide fast, relevant results and build search experiences with all of the features that users expect. Let's take a closer look at how this works.

8. To use Atlas Search, we need to create a search index on a MongoDB collection and write search queries using the $search or $searchMeta aggregation stages to retrieve and display relevant results. In this example query we'll be using $search. So now, let's use this Atlas Search Index and Query to find matches for the word "pasta" just like we did with that regex query earlier, except that Atlas Search is going to make this search more efficient and easier to manage.

9. By now, you probably know how indexes and queries work in MongoDB, but in Atlas Search they work differently.

10. Atlas Search has its own indexing technology based on Apache Lucene. The Atlas Search process, mongot, acts as a bridge between MongoDB's query engine and Lucene's search engine, handling both text indexing and querying.

11. When creating a search index, the data from the collection is transformed into a structured format using a process called tokenization, where text fields are broken into smaller components like words or phrases. We can customize how data is tokenized with different analyzers. These tokens are then stored in the index along with relevant metadata for quick retrieval during search queries.

12. Let's take a closer look at our example to learn more about how this works.

13. To implement Atlas Search, the first thing we need to do is create a Search index. For our recipe app, let's create a Search index for the food collection with the createSearchIndex method in the MongoDB Shell. First, we come up with an index name so that we can use it in our search queries. Let's use foodNameIndex for the index name. Next, we can decide to index specific fields or all fields in the document. We'll talk more about this later when we discuss static and dynamic mappings. Here, we're only indexing the dish field so that users can use keywords to find dishes. We also need to provide the data type of the dish field which, in this case, is a string.

14. Once we create this index, Atlas uses the Lucene engine to process and organize data in the food collection.

15. With the search index set, the mongot process can query documents we want to search.

16. So now, how do we execute a search query? We need to use another powerful tool known as aggregation. If you haven't already, or simply need a refresher, check out our aggregation skill.

17. To use aggregation with search, we use the search stage or searchMeta stage. $search is used to return documents that match the search criteria, while $searchMeta is used to retrieve metadata about the search results. It is important to note that the search stages must be first in the aggregation pipeline for a query to execute correctly.

18. For example, if we were to place a match stage before a search stage, we would get an error. This is because the match stage creates a new dataset that no longer has access to the search index.

19. The search stage performs a full text search on a specified field or fields that are defined in the search index.

20. Let's look at the Search query from our earlier example. Here we created an aggregation pipeline that uses the search stage with the foodNameIndex index created earlier. Next, we specify our query criteria. Here we're using the `text` operator to perform a text search. We'll explore more available operators in future lessons. Finally, we define the query and the field path we want to search on. We're searching for mentions of pasta within the dish field for now.

21. When we run this Search query, every document that's returned has pasta mentioned in the dish field. Atlas Search assigns a relevance-based score to each document in the result set. It then returns these documents ordered from highest to lowest score, making sure we see the most relevant results first.

22. So in our example, we know that these two documents at the top of the returned set have higher scores and are most closely associated with the search term, "pasta".

23. This relevance scoring uses the BM25 ranking algorithm, which is designed to analyze the relationship between query terms and indexed data in your MongoDB collection. MongoDB Atlas Search also has additional controls for customizing scoring behavior, allowing you to tailor relevance ranking for specific fields or attributes. Check out docs to learn more about how to adjust scoring and ranking.

24. Once we've created our Search Index and built our Search query, there are a few methods that can help you manage Atlas Search. To view all of your search indexes you can use the getSearchIndexes() method. To update an existing Search Index, use the updateSearchIndex method along with the new index definition. And to delete a Search index we can use the dropSearchIndex() method - but make sure that you evaluate the impact on your application first! You can also easily manage your Search indexes and test out your Search queries with MongoDB Atlas and Compass.

25. In this skill, we walked you through how to build search indexes and queries with these considerations in mind so you can take full advantage of Atlas Search.

26. First, let's recap what we learned in this lesson: MongoDB Atlas Search is an integrated full-text search service within Atlas, enabling sophisticated search experiences without separate infrastructure management.

27. The mongot process facilitates the ability to create search indexes and search queries.

28. To use Atlas Search with your Atlas cluster, you must first create a Search Index on a collection.

29. You can then perform search queries using the $search and $searchMeta aggregation pipeline stages.

30. Finally, we showed you shell methods that you can use to manage Atlas Search indexes, including getSearchIndexes(), updateSearchIndex(), and dropSearchIndex().
