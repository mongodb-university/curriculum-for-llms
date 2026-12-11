---
title: Implementing Atlas Search
lesson_number: 2
skill: search-fundamentals
kind: video_script
word_count: 1247
date_updated: 2025-06-26
learning_objectives:
  - Identify the importance of planning Atlas Search features before implementation
  - Identify the different components of the Atlas Search planning framework
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/search-fundamentals/search-fundamentals/implementing-atlas-search?page=1
---

1. To help you create a more intuitive and efficient search experience, a clear vision of your user experience is needed. This vision will also guide better technical decisions during Atlas Search implementation, preventing costly redesigns later.

2. In this video, we'll guide you through the essential planning steps you need to take before implementing Atlas Search features. We'll give you a list of critical questions to ask upfront and key considerations that will shape your implementation strategy.

3. We'll be working again with an example application for a movie streaming platform called mFlix. Our job is to transform the basic catalog browsing experience into an intuitive search experience that helps users quickly discover films they'll actually want to watch.

4. We'll build two features to accomplish this. First, users will be able to search the movies collection for movies matching specific criteria. Second, the system will display a count of movies matching a genre search.

5. Before we begin building Search indexes and queries for these features, we need to plan our approach by examining the movies collection and considering the Search experience we want our users to have.

6. To do this, we'll apply this list of questions to the mFlix scenario. Let's start by considering what our users are searching for. Understanding what our users are searching for will help us determine if we need to use the $search stage to return documents matching the search criteria or the $metaSearch stage to return metadata. The metadata can be used to provide us with counts of matching documents.

7. Remember, we're designing two features: The first feature will allow users to search for movies based on keywords or phrases, so they will expect to see matching content in their results. So, we'll use the $search stage in our Search query. But for the second feature, we only need to display a count of movies that match criteria. For this, so we will use the $searchMeta stage in the Search query.

8. Next, we need to determine which fields in the movie document contain likely search terms. This will help us decide whether to index a few fields, using static mappings or if we need to index all fields, using dynamic mappings when we create a Search index. An index with static mappings is typically much smaller than an index with dynamic mappings. We can also identify data types that we'll be working with.

9. To do that, let's take a look at this sample document from the movies collection. For feature one, since we only want to index the title, plot, and released fields we'll use static mappings for this index. As for the data types, title and plot are both strings and released is a date type. Knowing these data types will come in handy when we create our index.

10. For feature two, we only need to index the genre and released fields so we'll use static mappings for this index. For data types, genre is an array of strings and released is the date type. For this feature, we'll use a special datatype called a token that we'll learn more about later.

11. Next, we need to decide how closely a user's search term should match our data. This is going to help us to determine which operators to use when we create our Search query. Search terms may be exact, similar, or partial matches for the data in your Atlas cluster.

12. Exact means that the search term must match the stored data exactly. For example, searching for "Apple" will only match documents where "Apple" appears exactly, including case sensitivity and spelling. Similar means that the search term can match data that is phonetically close to the query or falls within a range. With similar matches, searching for "Apple" will match documents are apple is in a different case or appears in a compound word like pineapple. And Partial means that the search term can match parts of a word or phrase. For example, searching for "app" might match "Apple," "application," or "appealing," depending on the search configuration.

13. In our case, both features will have to use exact matching to accommodate search terms and similar matching to accommodate the date range. We'll show you how you can use operators to blend matching behaviors when we build the search queries for each feature.

14. Now we will decide if we need advanced text analysis. Text analysis tools, like analyzers, are helpful if your application requires text normalization, multi-language support, or more. The type of analyzer that you choose determines how text is broken into tokens when data is indexed. We'll stick with the default standard analyzer for both features here, but we recommend checking out the documentation to learn more about all of the options provided by Atlas Search.

15. Now we need to consider how we plan to present search results for users. We can adjust the presentation of search results in a Search query using score, sort, searchBefore, and searchAfter query options, or the facet collector. For example, we can use searchBefore and searchAfter to implement pagination in an application.

16. For now, since we want to display the most relevant movies first, a standard behavior, we won't use these options to adjust how results are returned for feature one. But, for feature two, we will use the facet collector to collect movies based on a date range. The facet collector categorizes and counts documents based on specific fields, often within defined ranges or categories. So it fits our need to use a date range.

17. Finally, we need to think about how we can optimize search performance. Atlas Search query performance is affected by your index configuration and the complexity of your queries. Let's start by looking at index configuration.

18. Search indexes take up space on disk and are continuously updated when documents are inserted, updated, or deleted.

19. To be as efficient as possible, we'll only index only fields that are critical to our two features. It is important to note that your data model can also impact index size. While we can index the entire document, this will increase the size of a Search index and potentially degrade performance.

20. MongoDB's documentation provides guidance for handling various data modeling patterns with Atlas Search.

21. Also, added complexity for Search queries in your search stage and subsequent pipeline stages will directly impact performance. Aim for a logical balance between query complexity and performance in your queries.

22. It's also important to know that Search queries will compete with regular database tasks, like adding, changing, or deleting data for the same resources. If your MongoDB cluster is handling these different operations at the same time, it could result in contention over CPU, memory, and disk I/O and lead to overall performance problems for your database.

23. To avoid this, MongoDB recommends using dedicated search nodes so that MongoDB and Search processes run on different nodes. Search nodes are specialized servers or instances in your MongoDB cluster that are only used for Atlas Search questions. This keeps them from slowing down your main database work. We'll be using an M10 cluster to prototype the two Search features for our demo. However, once in production, we recommend using an M30 or higher cluster with dedicated Search nodes.

24. Nice work! Let's recap what we covered in this lesson: We talked about planning how you implement Atlas Search will help you provide an excellent experience for users and avoid costly redesigns later on.

25. And, we walked you through a framework that you can use to help you plan out how you want to implement Atlas Search in your application.
