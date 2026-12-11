---
title: Preparing the Data
lesson_number: 3
skill: rag-with-mongodb
kind: video_script
word_count: 1580
date_updated: 2024-07-01
learning_objectives:
  - Identify the different data sources that can be used with RAG (unstructured vs structured data)
  - Implement the three phases of data ingestion (data collection, preparation, and ingestion)
  - Implement a chunking strategy using langchain.
  - Identify the importance of having overlap in the chunks of data.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:  
  course: https://learn.mongodb.com/courses/rag-with-mongodb
  lesson: https://learn.mongodb.com/learn/course/rag-with-mongodb/rag-with-mongodb/describe-chunking-strategies
---

1. Large language models are trained on a wide array of diverse data but there are still gaps in their knowledge. RAG helps fill in these gaps by supplementing the LLMs with additional sources of data.

2. And with RAG, we can use all kinds of data. It can be proprietary, structured or unstructured, text, video, or even images. You might be asking yourself, how? Well, let’s take a look together by preparing the data for our own RAG system.

3. In this lesson we'll learn how to ingest data. Ingestion  can be broken down into a three-step process - identifying data sources, preparing the data, and storing the data.

4. We'll spend most of our time preparing the data, where we'll sanitize it, chunk it into smaller sections, and create embeddings. If these terms are new to you, don't worry. We'll cover everything you need to get started in this video.

5. Before we get into ingestion, let’s recap how RAG works. The user provides a query which is vectorized and used to perform a vector search on the chunks of data in our MongoDB database. Chunks of data are returned and combined with the original query to form a prompt, which is sent to the LLM. The LLM uses the chunks of data along with its own data to generate a response to the query.

6. Now, let’s learn more about identifying, preparing, and storing data.

7. Just a quick note before we begin, we'll provide all the code you need after this video. And, you'll see in the code that we've already setup PyMongo and connected to our cluster.

8. Let’s start by identifying which data sources to use for our RAG system. This is an important step since it'll inform how we go about sanitizing the data in the next step.

9. We want to create an app that can answer questions about MongoDB. However, we don’t want to rely only on the LLM’s own training data because the LLM wasn't specifically trained to answer questions about MongoDB. The good news is we have tons of documentation and books we can rely on to help answer questions.

10. For this example, we'll use The Little Book of MongoDB as our data source since it has a good explanation of MongoDB’s functionality.

11. Books come in various formats, but for our purposes, we'll use the PDF version.

12. We’ll use the PyPDFLoader package to parse the pdf, since langchain has built-in support for it.

13. To use it, we specify the location of the pdf inside the loader. Then we load the contents of the pdf. The package splits it up by page and stores each page as an element in an array.

14. Let’s print the first page in the terminal.

15. Here, we see that the first page is empty, which makes sense since it's the cover of the book. We can also see it returns metadata. We’ll explore metadata a little later in the video.

16. Now that we have our data, let's sanitize it.  Sanitizing is the process of removing any sensitive or unnecessary data. Keep in mind, we'll create embeddings for the data we ingest. We don’t want to compromise performance and accuracy or waste money by generating embeddings for unnecessary data.

17. When working with data in multiple formats, sanitizing data can be tricky. Say you have one unstructured data source that's a PDF and another that's structured like an HTML page. Parsing a PDF is different from parsing an HTML page so it can get complicated.

18. One way to manage this is by converting everything to the same format. Markdown is a good option since it can be programmatically transformed and parsed easily.

19. In our case, we’re just using a PDF so we don’t have to convert it to markdown. But we still have work to do.

20. Remember how the first page of our pdf was empty? Let’s make sure we filter out any pages with no content.

21. To do this, we’ll create a cleaned\_pages array for the pages we want to keep. We’ll loop through the pages of our pdf. If the page has more than twenty words, we’ll push it to the cleaned\_pages array.

22. Now let’s print the first element of the cleaned\_pages array.

23. Instead of returning the empty cover page, it returns the first page with content. Nice!

24. Now that we have the data we need, it's time to chunk it.

25. In a RAG system, chunking means breaking large texts into smaller pieces. This allows the retrieval component of a RAG system to efficiently index and search through the data.

26. Remember, the chunks are used as context  in the prompt that is sent to the model. Having small relevant chunks helps the model  generate more precise and contextually appropriate responses.

27. There are many ways to chunk data: by  Sentence, paragraph, page, or section, or even semantically. New chunking methods are constantly being developed. So how do you determine which method to use?

28. You need to experiment. This will help you see what returns the best results for your data and common queries. Sadly, there is no one size fits all solution.

29. Currently, our pdf is split by page. We could keep it like this, but I know that each page has multiple paragraphs that cover different topics. I think it would be best if we chunk each paragraph, that way each chunk is relevant to a specific topic.

30. To do this I'll import the recursive text splitter package from langchain.

31. We’ll assign the recursive text splitter to a variable named text\_splitter. Next, I need to set the size for each chunk and the chunk overlap. I'll estimate the size of a paragraph here.  We’ll measure each chunk in tokens or words. Each chunk will be a maximum of 500 tokens, with a 150-token overlap with the previous chunk.  Token overlap ensures that important contextual information is preserved across different chunks of text.  After that, we’ll use the split\_document method from the text splitter, pass in the cleaned\_pages, and assign it to a variable named split\_docs which contains our chunks.

32. Let's go ahead and print one of the chunks. Last time we printed the first chunk, so this time let's check out a different one, such as the chunk at index 21\.

33. After running it, we notice that our chunks are smaller now. Additionally, this specific chunk focuses on a single topic: MongoDB collections. While overlapping sections are about MongoDB databases and documents.

34. Awesome, we have meaningful chunks! Now it's time to think about metadata.

35. We can leverage metadata to  improve performance. Atlas Vector Search allows you to pre filter the data before performing a search on the vectors, this narrows the search space and can help you efficiently find relevant results. To take advantage of this, we need meaningful metadata to filter on.

36. Currently, we have metadata on the data source and the page number, but let's collect additional metadata. There are many ways we could do this, but we'll use an LLM to generate additional metadata fields.

37. Let's use the create metadata tagger from langchain. For the LLM, we'll use GPT but feel free to use any generative model.

38. Let's put this code between the text\_splitter and split\_docs variables. First, we define a schema with the metadata we want, which instructs the LLM on what data to extract from each chunk. We'll get the title, an array of keywords, and a boolean indicating if the chunk has code or not. Next, we specify the LLM and provide the API key. After that, we use the create\_metadata\_tagger method, passing in the schema and LLM, and assign it to a variable called document\_transformer. Then, we create a variable named docs by calling the document\_transformer method with cleaned\_pages as the argument. This generates metadata for each page of the pdf.  Finally, we update split\_docs by passing in the docs variable. This chunks the pages and ensures each chunk has relevant metadata.

39. Let's print  the first element in the split\_docs array to see what the metadata looks like.

40. The metadata includes keywords relevant to the chunk, along with the title and other fields. Nice!

41. Now that we have our chunks and metadata, let's generate embeddings for each chunk and store them in Atlas.

42. For this, we’ll use OpenAI’s embedding model which we’ll import. We’ll also import MongoDBAtlasVectorSearch  from langchain.

43. Now let's generate embeddings. First, we’ll assign the embedding model to a variable named embeddings. After that, we call MongoDBAtlasVectorSearch which accepts the chunks we created, the embedding model, and the collection  where we'll store our chunks and their embeddings.

44. That’s it! Now we can run the script and wait for the magic to happen. It can take some time to ingest the data.

45. Once it’s complete, we can inspect the data in Atlas. As you can see, the collection has 173 documents. When we click on the collection, we can see each chunk along with its metadata and embeddings.

46. This is cool, right? Our pdf source probably won’t be updated frequently but keeping your chunks up-to-date could be a concern depending on your source data.

47. One way to keep your chunked data up-to-date is with a scheduled Atlas Trigger or a cronjob. You can pull in new/or updated information from your data sources on a set schedule. Then you can chunk it, generate metadata, create embeddings, and store it. This will ensure that your RAG system has fresh data.

48. Great job on learning a lot of new information! Let’s recap what we learned.

49. First, we learned that data ingestion  can be broken down into a three-step process: identifying the data, preparing it, and storing it.

50. When preparing our data, we  sanitized it by removing unnecessary data.

51. Next, we chunked our data, which means that we broke large texts into smaller pieces. This allows the retrieval component of a RAG system to efficiently index and search through the data.

52. Finally, we wrote a script that generates metadata and embeddings for each chunk, and inserts them into Atlas.

53. Stick around for the next video where we’ll build the retrieval component of our RAG system. See you there!
