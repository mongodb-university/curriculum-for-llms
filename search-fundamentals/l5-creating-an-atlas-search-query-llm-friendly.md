---
title: Creating an Atlas Search Query
lesson_number: 5
skill: search-fundamentals
kind: video_script
word_count: 1053
date_updated: 2025-06-26
learning_objectives:
  - Create a search query
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/search-fundamentals/search-fundamentals/creating-an-atlas-search-query?page=1
---

1. With your Atlas Search index perfectly crafted and ready, the next step is to make your data truly discoverable.

2. Atlas Search Queries allow you to execute rich, flexible search operations, such as text matching, faceted search, and relevance-based scoring, directly on your indexed data.

3. In this video, we'll show you how to build a Search Query that leverages your Search indexes. We'll build a Search Query for a feature of our mFlix app.

4. Let's quickly review where we are in the process of implementing Atlas Search features in mFlix.

5. We've been working on the keyword-movie Feature, which allows users to search the movies database for movies matching key words in the title and plot description. They'll also be able to specify a date range for the movie release. We created the titlePlotReleasedIndex for this feature and now we need to build a Search query that uses the index.

6. To do this, we need to use MongoDB's aggregation framework.

7. Atlas Search enables the $search stage to return documents from a collection and the $searchMeta stage to return metadata about the search results. We'll use the $searchMeta stage to build the second feature later.

8. But to build this feature, we'll be using the $search stage because we want this query to return contents from movie documents. Remember, $search and $metaSearch stages must be the first stage in an aggregation pipeline or in a sub-pipeline. We've include the name of the index that we created for this feature in the pipeline.

9. Next, we need to add query operators or collectors. These are the fundamental building blocks of a Search stage.

10. Query operators define the criteria for matching documents. They work by targeting individual fields or paths within your Atlas Search index to specify exactly what you're searching for.

11. Atlas Search provides numerous operators for different search scenarios, but we'll focus on a few in this demo that are commonly used: text, range, and compound operators.

12. Query collectors are used to return a document representing the metadata results of your Atlas Search query. We'll take a closer look at collectors later when we work on our the second feature for our mflix app.

13. First, we'll add the text operator to our $search stage, which performs a full-text search on the fields that we specify. We'll use this operator to match the user's query terms with content from the title and plot fields. We can also add the fuzzy option allowing queries to return results that match terms approximately. This way, users can misspell a search term and still get relevant results.

14. Let's test it out by running the query with the term investigation spelled correctly then run it again spelled incorrectly.

15. When we run the query with the keyword "investigation" spelled correctly, these are some of our results. Looks good! Note we see different forms of the word `investigation`, like "investigating and investigor, in both the title and plot fields of these results.

16. When we run the same query but misspell investigation, we also get results that are relevant to the search term. This is exactly what we want our keyword-movie feature to do. Note that there are many ways we can tune the results of fuzzy search that go beyond the scope of this video. If you're interested in learning more about the fuzzy option, check out our documentation.

17. Ok, so now users can search the title and plot for key terms. Users also need to be able to specify a date range for their movie selection.

18. In this case, how do we include more than one query operator within a Search query? That's where the compound operator comes in.

19. The compound operator in MongoDB Atlas Search is used to combine multiple query operators and logical rules within a single $search stage.

20. This operator works through distinct clauses that define how different search conditions should be evaluated and combined.

21. These clauses include: must clauses that require documents to match specified conditions, mustNot clauses that exclude documents matching certain criteria, should clauses that boost relevance scores for matching documents without requiring them, and filter clauses that restrict results without affecting scoring. Atlas Search uses these clauses along with relevance scores to determine which documents best match your search criteria.

22. You can also combine multiple clauses within a single compound operator. This allows you to create precise search logic that both requires certain conditions and explicitly excludes others. When implementing logical clauses, it's important to experiment to make sure that users get best results.

23. In our case, the keyword-movie feature needs to use exact matching for search terms and similar matching for the date range.

24. We'll use a combination of a must clause and the range operator to do this.

25. Let's change our Search query by adding the compound operator to our search stage with a must clause. This way any document returned will be an exact match for the criteria in this clause.

26. Within the must clause, we have the text operator that we tested earlier. We've also added the range operator. It uses the released field as the path and searches for movies that fall within a specified date range. For this query, we are looking for movies that were released between the years 2000 and 2011.

27. Lastly, we will add two stages to the pipeline after the search stage. First, we add a limit stage so we only return the top three results and then we add a projection stage so we're only returning the title, plot, and released fields.

28. When we run the investigation Search query again, we get these three results. All results are relevant to the search term and fall within the release date that we specified.

29. Nice work! We successfully created our keyword-movie search feature for the app.

30. Before we move on, let's recap what we covered in this video. You learned that in order to build a Search query with Atlas Search, we need to use either the $search stage or the $searchMeta stage with MongoDB's aggregation framework.

31. Within a search stage, we can use query operators to define the criteria for matching documents.

32. We showed you how to use the compound operator with logical clauses to combine multiple query operators within a single search stage.

33. Finally, we completed our work on feature one by building and testing a Search query that uses the titlePlotReleasedIndex.
