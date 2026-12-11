---
title: "Tune The Search Index To Return Exact Matches First"
lesson_number: 4
skill: autocomplete-with-atlas-search
kind: video_script
word_count: 592
date_updated: 2024-05-21
learning_objectives:
  - "Configure an autocomplete query to score exact matches higher"
  - "Perform an autocomplete query on multiple fields using the compound operator"
audience:
  - llm
  - agents
purpose: "This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption."
mdb-learn-link:
  course: https://learn.mongodb.com/courses/autocomplete-with-atlas-search
  lesson: https://learn.mongodb.com/learn/course/autocomplete-with-atlas-search/lesson-4-tune-the-search-index-to-return-exact-matches-first/learn
---

1. If you’ve made it this far, you know how autocomplete works under the hood, how to create a search index with the autocomplete field type, and how to use the autocomplete operator in a query. Now, let’s take a moment to explore some edge cases related to the autocomplete operator. For instance, let’s say we want to search for the exact title of a movie. What do you think will happen to our results? You might be surprised.

2. In this lesson, you’ll learn how autocomplete deals with exact matches, and how we can tune our search index to account for them.

3. So far, we’ve set the value of tokenOrder to sequential. This ensures that the tokens from our search will be in sequential order somewhere in the title. But what happens if we search for a movie by its exact name? Let’s take a look. We’ll search for one of the classics from the Star Wars franchise: Star Wars: Episode Six \- Return of The Jedi. Let’s run the query.

4. Hmm, do you see that? Even though we searched for the movie by its exact title, it’s not the highest-scoring result. Why did this happen?

5. It all goes back to tokenization. Let me explain. When we index a field as the autocomplete type, Atlas Search can’t determine if the query string is an exact match for the indexed text. This stems from the fact that the tokens generated are not large enough to hold the entire title. Remember, when we created our index, we set the maxGrams to 7\.

6. This doesn’t mean we’re out of luck. We can adjust a few things to boost the score of exact matches. First, we index the field twice: once for autocomplete, and then again as a separate string type. Then, we use the compound operator in our query. This way, we can use both the text and autocomplete operators to get the best matches for our query.

7. Here we go. Let’s start by adding the string type to our field mappings. This is where we defined the title as the autocomplete field type. Then we add the second type below it. The string field type will support text search when we add the text operator to our query.

8. Next, we update the $search stage to use the compound operator. Remember that the compound operator combines two or more operators, or clauses, into a single query. We’ll use the compound operator to boost the score of exact matches by combining autocomplete and text in a single query with a should clause.

9. We’ll store both the autocomplete and text operator queries in variables to make it easier to read. Notice that both the autocomplete operator and the text operator query the movie title, Star Wars Episode six \- Return of the Jedi.

10. Now let’s use these two variables in our should clause. Because the should clause contains two operators, we set the minimumShouldMatch option to one. This means that Atlas Search must find a match for at least one of the operators.

11. When we run the query with the $project stage, we see that Star Wars Episode six is now the top result. Great!

12. Something to keep in mind is that when it comes to boosting results, we’re not limited to searching a single field. We can also search across multiple fields by using the same method of combining the autocomplete and text operators.

13. By combining these operators in our query, users can now find the movie they’re looking for when searching by the exact title.

14. Great work! Let’s recap what we covered in this video. You learned that we can boost the score of exact matches by: Indexing a field as both autocomplete and string types, and by Using the compound operator in our query. By boosting the score of exact matches, we ensure that those appear at the top of our results.

15. Stay tuned, because in the next lesson, we’ll look at another edge case users might encounter. Plus, we’ll explore what to do once we’re satisfied with our autocomplete feature. See you there.
