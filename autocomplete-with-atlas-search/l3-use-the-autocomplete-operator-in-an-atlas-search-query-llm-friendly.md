---
title: "Use The Autocomplete Operator In An Atlas Search Query"
lesson_number: 3
skill: autocomplete-with-atlas-search
kind: video_script
word_count: 512
date_updated: 2024-05-21
learning_objectives:
  - "Use autocomplete operator with $search stage"
  - "Explain optional parameters like tokenOrder (any or sequential order matching), fuzzy (for typo tolerance), and score modifiers to control result ranking"
audience:
  - llm
  - agents
purpose: "This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption."
mdb-learn-link:
  course: https://learn.mongodb.com/courses/autocomplete-with-atlas-search
  lesson: https://learn.mongodb.com/learn/course/autocomplete-with-atlas-search/lesson-3-use-the-autocomplete-operator-in-an-atlas-search-query/learn
---

1. Welcome back! We’ve arrived at the heart of this unit: using the autocomplete operator in an Atlas Search query.

2. In this lesson, we’ll create a search stage that leverages the autocomplete operator. We’ll also explore how token order can affect the results of a query. Are you ready? Let’s get to it.

3. If you’ve completed the other units in this course, then you’re familiar with creating queries in Atlas Search using other operators. The good news is that the autocomplete operator isn’t much different. We need the name of the index we just created. And we set the path to `title` because that's the field we’re targeting.

4. Next, we have the fuzzy option, which helps users if they misspell their search terms or make a typo. Like most people, I am not immune to typos but we’re going to skip fuzzy since we've covered it in previous units. If you want to learn more about the fuzzy option, check out our unit on advanced Atlas Search queries.

5. After that, we have the score option. This option allows us to manipulate the score assigned by Atlas Search to a result. We can boost the score by using a numerical factor, assigning results a constant value, or using an expression or function to transform the score. We won't use the score option in this unit, so check out the MongoDB Atlas Search documentation for more information.

6. Up next is the tokenOrder option, which determines how the order of the tokens will affect our search results. Setting the order to “any” means that tokens in the query can appear in any order in the target field, which is “title” in this case. Or we can set it to “sequential,” which means the query tokens must appear next to each other in the specified order.

7. To show the difference between these two settings, let’s set our tokenOrder to “any” and the query “Wars Star”.

8. We also add a projection stage to focus the output on what we want to see.

9. When we run the query, the returned titles all contain the search terms “Wars” and “Star”

10. So you can see that using the “any” value is useful if the order of the search terms doesn’t matter. But, in our case, we want the sequence of tokens in the query to match the sequence of tokens in the title.

11. So let’s change the tokenOrder value to sequential and see what happens.

12. This time, we don’t have any results! This is because there are no movies in our movie catalog with the title “Wars Star”.

13. As you can see, tokenOrder is one way we can control the results that users will get. In later lessons, we’ll explore other ways to tune our results.

14. But before we move on, let’s quickly recap what you learned in this lesson. First, you learned how to create a search query that leverages the autocomplete operator. You also learned the tokenOrder option determines the role token order plays when matching tokens.

15. See you in the next lesson for more fun with autocomplete.
