---
title: "Tune the Search Index to Return Results that Start with the Query Phrase"
lesson_number: 5
skill: autocomplete-with-atlas-search
kind: video_script
word_count: 801
date_updated: 2024-05-21
learning_objectives:
  - "Compare/contrast how keyword analyzer works with autocomplete field type vs. standard analyzer"
  - "Create a search index with the autocomplete field type so that results start with the query phrase"
  - "Describe how keyword analyzer and maxGrams work together to get matches for longer phrases"
audience:
  - llm
  - agents
purpose: "This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption."
mdb-learn-link:
  course: https://learn.mongodb.com/courses/autocomplete-with-atlas-search
  lesson: https://learn.mongodb.com/learn/course/autocomplete-with-atlas-search/lesson-5-tune-the-search-index-to-return-results-that-start-with-the-query-phrase/learn
---

1. Welcome! Our autocomplete feature is coming along nicely, but let’s explore another edge case that we might want to account for.

2. In this lesson, you’ll learn how to ensure all results start with the query phrase. We’ll determine whether the trade-offs are worth it for our movie catalog app, and then go over the next steps for implementing autocomplete in an application. There’s a lot to cover, so let’s get started.

3. First, let’s go back to one of our earlier examples and query for the movie Star Wars using the autocomplete operator.

4. Looking at our results, we see that every title has “Star Wars” in sequential order, which is what we want. Currently, our query phrase “star wars” can be either at the beginning, middle, or end of the title. But what if we only want movies that *begin* with star wars?

5. One way to do this is by updating our search index to use the keyword analyzer. This will ensure that each result begins with the query phrase “star wars”. To fully understand why this works, let’s take a look at what’s happening to our tokens.

6. Under the hood, the keyword analyzer is tokenizing the entire input as a single token. Then that token gets sent to the tokenizer, which further tokenizes the query.

7. Given that our maxGrams is set to seven, the resulting tokens end up being: “Star”, “Star {SPACE}”, “Star W”, and finally “Star W-a”. Once we arrive at our maxGrams, tokenization stops, since the keyword analyzer only gives one token. Looking at the sub-tokens, it appears that a large portion of our input string was not tokenized. Keep in mind that when the query string is longer than maxGrams the result set may not be the best. One option is to increase maxGrams however that will also increase the size of the index which can potentially degrade performance.

8. Notice that this is a bit different from the standard analyzer, which creates tokens for each word in the string. Those tokens are then further broken down into sub-tokens based on the tokenization strategy.

9. Now that we’ve updated our index, let’s run the query again.

10. Looks like it worked! Every title starts with “Star Wars”

11. Using the keyword analyzer can be a nice workaround for making sure our results start with the query phrase. But it does come with some trade-offs when using it with autocomplete.

12. First, when using the keyword analyzer with autocomplete, the end user needs to know exactly what they want to search for. Next, if foldDiacritics is set to false when using the keyword analyzer, queries become case sensitive. This is because when foldDiacritics is set to true, it acts like a filter that normalizes the string input. Finally, if the query phrase or search term is longer than the maxGrams, the results may not be what you expect. To account for any possible number of tokens for every movie title in our catalog, we would need to set our maxGrams value to a large number.

13. With these limitations in mind, we’ll forgo using the keyword analyzer and use the standard analyzer instead. After all, when searching for movies, it’s not crucial for the title to begin with the query phrase.

14. Nice work! At this point, we’ve covered a few ways that we can tune the autocomplete functionality for our movie catalog app.

15. So what’s next? We can’t expect our users to write their own aggregation search stages to find the movie they’re interested in.

16. As it turns out, MongoDB has us covered with Atlas App Services. From here, we can create a simple REST API that receives the user’s input and issues the database query.

17. With autocomplete, every time we add a new character to our search terms, the result set is updated. This has the potential of getting out of hand with the amount of requests being sent back and forth between the server and client.

18. One way to handle this is client-side buffering, where a query is issued only after user input stops for a certain number of seconds.

19. For instance, if a user is entering “Star Wars”, we could make it so the POST request isn’t called until the user stops typing for a second.

20. With this setup, users of our app can search for any movie they want with a little help from autocomplete.

21. Great work! Let’s take a moment to recap.

22. First, you learned that we can use the keyword analyzer to ensure our results start with the query phrase.

23. You also learned that this approach has some limitations. First, the query must be an exact match. Next, the query will become case\-sensitive if foldDiacritics is set to false. And finally, if the query phrase is longer than the maxGrams, the results may not be what you expect.

24. See you next time!
