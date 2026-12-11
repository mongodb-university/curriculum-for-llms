---
title: "Configure a Vector Index"
lesson_number: 4
skill: vector-search-fundamentals
kind: video_script
word_count: 1104
date_updated: 2024-04-10
learning_objectives:
  - "Create a search index with vector that has the correct amount of dimensions"
  - "Define each similarity field option (euclidean, cosine, dotproduct) and their use cases"
  - "Understand quantization options (\"none\", \"scalar\", and \"binary\") and their trade-offs regarding accuracy, memory usage, and performance."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-fundamentals
  lesson: https://learn.mongodb.com/learn/course/vector-search-fundamentals/vector-search-fundamentals/perform-a-vector-search?page=2
---

1. Welcome back! Now that we have a sense for how things work under the hood let's configure an Atlas Vector Index.

2. If you're familiar with Atlas Search, you'll find that configuring an index for Vector Search is similar to configuring an index for Atlas Search. The main difference is that we use a vector field type mapping in the search index definition.

3. But before we configure our vector search index, let’s discuss two limitations. The first one may seem obvious, but it's worth stating. We can only use the vector field type on fields that contain vector embeddings. Second, we can't index fields in subdocuments that live inside an array field. So you should not store your embeddings field in a document that's part of an array of documents.

4. With that in mind, let’s get to the fun part and configure our vector search index.

5. To start, let's use the create search index method to create this index on the movies collection. Next, we'll name the index vectorPlotIndex since we're indexing the vector embeddings. After that, we specify that this is a vector search index. If we leave this blank, it'll default to a regular search index.

6. Now let’s configure the index definition. We use the fields option to specify which fields to filter and index, so we'll define the field type as vector. In the path, we specify the field that contains our embeddings,  so: the plot underscore embeddings field.  Then, we define the number of dimensions. We'll use a model with 1536 dimensions.

7. Now, you may be wondering, what you should do if you don’t know or can’t remember the number of dimensions from your model?  You can always find this information in the documentation for your embedding model. Or, if you've already generated the embeddings, you can count the number of elements  in the embeddings array field, because each element represents one dimension.

8. Once we've defined the number of dimensions we need to choose a similarity function. We have three choices: euclidean, cosine, or dotProduct.

9. Each of these measure similarity between vectors across multiple dimensions in a different way so they can lead to vastly different results. Let's briefly go over each one of them.

10. Euclidean similarity uses the distance between vectors in a multidimensional space. The underlying formula is derived from the pythagorean theorem and generalized for any number of dimensions.

11. Cosine similarity uses the angle between vectors.  Note that cosine does not take magnitude into account and you can't use zero magnitude vectors with cosine. To measure cosine similarity, we recommend that you normalize your vectors and use dotProduct instead.

12. Finally, we have dotProduct.  Similar to cosine, it uses the angle between the vectors, however, it also takes magnitude into consideration. To use dotProduct, the vector must be normalized to unit length at index- and query-time.

13. So given all this, how do we choose  the correct similarity function?  The first thing you should do is check your embedding model’s documentation to see what the model was trained with. This will ensure optimal results. If that doesn’t work, you’ll have to experiment with each one to see what returns the best results.

14. Now, back to our vector search index. The embedding model we chose uses cosine.

15. We have three quantization options: "none", "scalar", or "binary". Each of these handles vector compression differently, offering distinct trade-offs between accuracy, memory usage, and performance. Let's briefly go over each one of them.

16. "none" uses full-fidelity vectors with no compression. This maintains maximum accuracy but requires the most memory and storage.

17. "scalar" converts float32 values to int8 integers, providing 3.75× RAM reduction while maintaining near-identical search accuracy. It's ideal for balancing performance with quality.

18. "binary" converts float32 values to single bits, delivering 24× RAM reduction and maximum speed. This retains up to 95% search accuracy, making it perfect when storage efficiency is paramount.

19. So how do we choose the correct quantization method? Consider your dataset size, accuracy requirements, and resource constraints. For smaller datasets, use "none". For larger datasets needing memory optimization, "scalar" provides excellent balance. For massive scale with tight resource budgets, "binary" offers the most aggressive optimization.

20. Additionally, you have the ability to bring pre-quantized vectors directly to Atlas. If your embedding provider or preprocessing pipeline already outputs quantized vectors, Atlas can ingest these directly, giving you even more control over your quantization strategy and potentially reducing storage costs from the moment of ingestion.

21. Now that we know a little bit about quantization, let’s update our index definition. Since we have a large dataset and we’re not concerned about resource costs, we’ll go with scalar vector quantization. With that complete, let’s move on to adding a pre-filter to our index.

22. Alright, now that we've selected a similarity function, we could stop here and create this index but let's add a pre-filter. Pre-filtering makes search operations more efficient by filtering out irrelevant data and narrowing down the search space. We’ll use a filter when we write a query, so let’s configure our index for it.

23. We define our filter below the vector field type definition. Then, in the path, we specify the field to filter on. Let's filter on the year field, which will allow us to focus on movies from specific years when we search.

24. Currently, we can only filter on fields with numbers, strings, and booleans as values. Filtering for more data types will be released in the future, so be sure to check the documentation for any updates.

25. Now that we've added a filter, let's create the vector search index. We’ll receive a confirmation message signifying that our index is being built.

26. Behind the scenes, the index is building an HNSW graph using the embeddings we generated for the movie data and any other metadata we’d like to filter our queries on.

27. Because HNSW builds and indexes a graph that contains thousands of dimensions, it's important to keep in mind that HNSW is memory constrained. To account for this, we recommend using dedicated search nodes for your vector search workloads.

28. This will ensure that you have resource isolation from your main cluster operations, so you can meet your search workload’s indexing and query needs in a cost-effective way.

29. Awesome job, let’s recap what we learned. First, we learned that we need to use the vector field type when configuring a search index for vector search.

30. Next, we learned about the euclidean, cosine, and dotProduct similarity functions.

31. Finally, we learned how to add a filter to our index.

32. That was a lot of really neat information, but don't go away because now we get to run some searches!  See you soon.
