---
title: Retrieving the Data
lesson_number: 5
skill: rag-with-mongodb
kind: video_script
word_count: 1106
date_updated: 2024-08-02
learning_objectives:
  - Identify the purpose of the retriever
  - Implement a retriever with a prefilter and post filter using langchain
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:  
  course: https://learn.mongodb.com/courses/rag-with-mongodb
  lesson: https://learn.mongodb.com/learn/course/rag-with-mongodb/rag-with-mongodb/create-a-rag-application
---

1. Now that we have chunks of data and their embeddings stored in Atlas, it’s time to use them.

2. In this video, we'll learn about the retriever component of a RAG system and how to implement it.  Remember, all the code will be provided after this video.

3. First, I'll create a file named rag.py and include references to the database and collection that store the chunks we've created. Additionally, I'll specify the name of the vector search index. Next, let's create that index in Atlas.

4. If you're unsure how to create a vector search index, check out our video on vector search indexes.  For now, we set the path to the field with embeddings  and define the type as vector. We’ll also include the hasCode field as a filter. This will allow us to prefilter on the hasCode field when we query.  Now I'll paste this Atlas Search Index definition into the Atlas UI off screen.

5. Okay, we have the setup out of the way. Let’s zoom in on the retriever component.

6. The main job of the retriever is to take the user’s query and find chunks that relate to the query. Does this sound familiar?

7. That’s because this is exactly what Atlas Vector Search does. We take the user’s query, send it through the same embedding model that we used on our chunks of data, and then use $vectorSearch to find similarities.

8. With that in mind, let’s implement the retriever in our app. First, we need to point langchain to our data and embeddings in Atlas by setting up our vectorstore.

9. To do this, we import MongoDBAtlasVectorSearch from the langchain mongodb package at the top of the file. We’ll also import the embedding model so it can be used to vectorize queries.  Keep in mind that we have to use the same embedding model for both the queries and the chunks.

10. Next, we’ll create a variable named vectorStore to set MongoDB Atlas as our vector store. This variable will use the from\_connection\_string method on the MongoDBAtlasVectorSearch class.

11. Inside this method we’ll provide the Atlas connection string for our cluster. Next, we provide the name of the database and collection that has our chunks. And after that, we specify the embedding model and its API key. Lastly, we specify our vector search index.

12. We can now use the vectorStore variable anytime we need to interact with Atlas Vector Search. Let’s run a query to see how it works.

13. We'll create a function named query\_data that takes a query string as an argument. This function will hold all of our RAG system’s logic. Next, we'll use the as\_retriever method on the vectorStore variable and assign the result to a variable named retriever, setting Atlas Vector Search as our retriever. The retriever expects a couple of arguments: the search\_type, which determines the kind of search to perform, and the search\_kwargs. For search\_type, we can choose from similarity, similarity\_score\_threshold, or maximal marginal relevance. Let's use similarity for now since we’re not doing anything extra with the score yet.  In search\_kwargs, we'll define k which is used to specify the number of documents to return, and set it to three. Finally, we'll invoke our retriever with the query string and add a print statement to display the results.

14. Now let's test the query\_data function by passing in a string as a query. Remember, our chunks are related to MongoDB. So let’s search for the phrase “When did MongoDB begin supporting multi-document transactions?”.

15. The console is a little messy so I cleaned it up for us to view. As you can see, the page content field is related to MongoDB transactions. We also see that metadata was returned.

16. Speaking of metadata, we can leverage it to improve the performance of our retriever, by prefiltering!

17. If you recall, Atlas Vector Search can prefilter documents before performing a vector search. This reduces the number of vectors Atlas has to search which decreases the computational overhead and improves latency. Let’s pre-filter for chunks that don't have code.

18. Back in the editor, we’ll add a pre\_filter field to the search\_kwargs object. Here, we specify the field we want to pre filter on. To filter on a field, it must be indexed.  We added the hasCode field to our vector index, so let’s find every chunk without code.

19. Now when we run the function again, we can see the returned document does not have code based on the hasCode field. As you can see prefiltering is a great way to avoid searching through every chunk.

20. Another way we can  influence our query results is with the score.

21. We can use the score to modify our results by adding another filter that removes results below a certain score. This is where similarity\_score\_threshold for the search\_type comes into play.

22. To do this, let's update the search type field to use similarity\_score\_threshold. And, we have to update the search\_kwargs field to include the score\_threshold. We'll set it to 0.01 so no documents with a score below 0.01 are returned.

23. You might be thinking why 0.01? This seems low compared to the relevance scores calculated by Atlas Vector Search. That’s correct, but  Langchain's search type with similarity\_score\_threshold normalizes the vector's score which results in lower scores. Langchain also uses a slightly different similarity function than Atlas Vector Search, which explains some of the difference. So when using this option it's a good idea to experiment with different thresholds.

24. Now when we run it again, we can see that not much has changed but behind the scenes the search results that were returned were further filtered by the score of the returned document. In other words, every returned document scored higher than the score threshold we set.

25. Great work. Now we have a good idea of how the retriever works but this is only one part of RAG. Next we need to work on the answer generation component.

26. Before we do that, let’s clean up our example so we can build on it in the next video. I'll remove the prefilter and score threshold. I'll also remove where we invoke the retriever. Lastly, I'll change the search type back to similarity since we’re not using a score threshold.

27. With our code ready for the next video, let’s recap what we learned.

28. First, we learned that the retriever processes the user's query to find relevant chunks of information. Next, we discovered that Atlas Vector Search is ideally suited to serve as the retriever in a RAG system.

29. Finally, we explored how to prefilter on a metadata field and filter based on score.

30. See you in the next video, where we’ll finish putting our application together.
