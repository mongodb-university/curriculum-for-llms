---
title: "Creating Embeddings"
lesson_number: 2
skill: vector-search-fundamentals
kind: video_script
word_count: 1054
date_updated: 2024-04-10
learning_objectives:
  - "Identify which type of of large language model to use (Embedding)"
  - "Create embeddings for your Atlas data"
  - "Use Atlas triggers to add embeddings to our existing data"
  - "Explain how Atlas and the embedding model interact with each other"
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/vector-search-fundamentals/vector-search-fundamentals/store-embeddings
---

1. Well that was fun wasn't it? And now that you know the difference between sparse and dense vectors, let’s focus on dense vectors and generate some embeddings.

2. You may have heard that you can generate vector embeddings with Large language models or LLMs, but did you know that they're not one size fits all? Some are for text generation, some are for classification, and others are specifically for vector embeddings. The accuracy of your results is directly related to the embedding model.

3. In this lesson, we’ll learn about embedding models, a type of large language model that generates vector embeddings for data. We’ll also use an embedding model to generate embeddings for our movie catalog data. Let's get started!

4. There are a lot of embedding models to choose from, and by the time you're watching this, there will be even more.

5. When examining embedding models, you'll want to make note of the number of dimensions the embedding model provides.  Currently Atlas Vector Search supports up to 4096 dimensions but by the time you're watching this that could increase. A common misconception is that the more dimensions you have the better the results will be.  This is not necessarily true. It’s important to experiment with different models to determine what works best for your use case.

6. For this lesson, we’ll use a popular text embedding model from OpenAI to create embeddings for our movies.

7. After we chose the embedding model, we also created an API key.   We’ll use this later to retrieve the vector embeddings.

8. OK, we have an existing movie catalog full of documents that need embeddings. And once we have them, we'll need to keep them up to date. So let's break this down into two steps. First, we'll install an event trigger to keep our embeddings up to date when the underlying documents change or we get a new document. That way we're covered as our collection grows.  Second, we need a batch job to generate embeddings for our existing documents Using this approach keeps our embeddings up to date starting now while we slowly update the existing documents.

9. We’ll create a function that takes the plot field from a document and sends it to the embedding model.  The embedding model will generate a vector embedding and return it.  Once complete, we’ll add the vector embedding array for the movie document as a new field or update it, if it already exists.

10. By the way, this is one of the really cool things about Atlas Vector Search. Our vector embeddings are stored alongside the rest of our data, so we don't need a secondary database just for vector embeddings.

11. Alright, first up is our event trigger. There are many ways to do this but Atlas makes it very easy using its trigger facility.

12. We'll configure an Atlas Trigger to run a JavaScript function every time a document is inserted, updated or replaced.

13. Here, on the triggers tab in the Atlas dashboard click on add a trigger.

14. Use the database trigger type  and we’ll have this trigger watch for events at the collection level. Now, let's link the trigger to a cluster labeled “Cluster0”. Then, we specify which  database,  <pause>  and collection to listen to.

15. We tell the trigger to execute every time a document is inserted, updated, or replaced. Finally, we give the trigger access to the full document.

16. Now that we've configured the trigger, let's create the function for it.

17. First we access the document. Next, we define the URL that we'll send API requests to.  After that, we specify the API key for the embedding model. I stored mine in Atlas App Services.

18. Now let's write the post request to the embedding model. We'll send the API key in the header. In the body, we specify the field that we want an embedding for. In this case, I'm using the plot field. We also include the name of the model.

19. Once we receive a response from the embedding model, we need to parse the body text. After that, we’ll save the embedding we received to a variable named embedding. Next, we specify the movie collection that holds our documents. And now we update our document and set a new field labeled plot_embedding which holds the embedding we just generated from the embedding model.

20. Let's wrap up the function by creating some basic error handling. Cause you never know what can happen.

21. Once we’ve added this function, we can give our trigger a name.  We’ll name  it “embeddings”. *<scroll down>*  Finally, let's save the new function and trigger with the “Save” button.

22. With the event trigger in place it's time to update the existing corpus of documents.

23. We're going to use python to create a function that retrieves the embeddings. We can then loop through our data and add embeddings to each document. Obviously, this is not the most efficient approach, especially with large datasets. A much more efficient approach would be to batch multiple documents to openAI but this is just for illustration purposes.

24. Also, keep in mind, you are not limited to Python. MongoDB supports a multitude of languages and we're always adding more. Check out the MongoDB documentation for information on all supported programming languages.

25. OK, let’s create a function named get_embeddings which accepts a string First, we define the URL that we’ll send the API request to. You can obtain this URL from the documentation of your embedding model. Next, we assemble the header that has the API key for the embedding model. Keep this hidden and don't share it! After that, we create the body of the request which specifies the field we want the embedding for and the name of the model.. Finally, we send the post request to the embedding model and receive the embedding.

26. Now, we can take this function and add it to our application code anywhere you need to generate embeddings.

27. Great work! Let's recap. In this video, you learned that an embedding model is a type of large language model that generates vector embeddings for data.

28. You then learned how to generate embeddings for your data and add the embeddings array to your documents. We did this using Atlas Triggers and Python, but you can implement it any way you like.

29. Now that we have our embeddings, in the next video we'll learn how they're indexed. See you there!
