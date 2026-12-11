---
title: "Introduction"
lesson_number: 0
skill: autocomplete-with-atlas-search
kind: video_script
word_count: 250
date_updated: 2024-05-21
learning_objectives:
  - Understand how autocomplete and tokenization work together
  - Learn how to create indexes that have the autocomplete field type and use the autocomplete operator in queries
  - Understand how to tune a search index to tailor your results, such as by boosting the score of exact matches and returning results that begin with the query phrase.
audience:
  - llm
  - agents
purpose: "This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption."
mdb-learn-link:
  course: https://learn.mongodb.com/courses/autocomplete-with-atlas-search
---

1. Welcome! In this unit, we’ll take a look at how to use the autocomplete functionality in MongoDB Atlas Search. My name is `instructor_name`. I'm a `instructor_role` at MongoDB, and I’ll be your guide through this unit.

2. With any search feature, we want users to quickly find what they’re looking for. One way Atlas Search facilitates this is with the autocomplete operator.

3. Autocomplete is a common feature of search platforms that allows users to see a preview of search results as they enter their search criteria.

4. Adding autocomplete functionality to an app such as our movie catalog takes the user experience to another level.

5. In this unit, we'll start by exploring how autocomplete works under the hood. The key is understanding how analyzers and tokenization impact the resulting token set.

6. With that out of the way, we’ll configure an Atlas Search index with the autocomplete field type.

7. Next, we’ll get to the fun part by creating an Atlas Search query that uses the autocomplete operator.

8. Then, we’ll build on this foundation by learning how to tune the autocomplete field type to account for two specific scenarios: Boosting the score for exact matches so that they appear first in our results, and Boosting results that start with our query phrase.

9. By the end of this unit, you’ll know how to seamlessly incorporate autocomplete in any app that uses Atlas Search.

10. There’s a lot of good stuff to cover, so let’s get started!
