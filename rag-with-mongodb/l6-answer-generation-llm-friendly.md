---
title: Answer Generation
lesson_number: 6
skill: rag-with-mongodb
kind: video_script
word_count: 1085
date_updated: 2024-06-28
learning_objectives:
  - Implement a generator using langchain
  - Understand that the generator is a separate model from the one used to generate embeddings.
  - Implement a RAG pipeline using LCEL.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:  
  course: https://learn.mongodb.com/courses/rag-with-mongodb
  lesson: https://learn.mongodb.com/learn/course/rag-with-mongodb/rag-with-mongodb/create-a-rag-application?page=3
---

1. Welcome back! In the previous video we built a retriever which took the user’s query,vectorized it, and then used Atlas Vector Search to return relevant chunks of data. Now let's use those chunks to generate a response to the query and check if our RAG system works!

2. We’re going to build on the code from the last lesson. If you recall, we set MongoDB Atlas as our vector store in langchain. Then we defined a function called query\_data which holds the retriever.

3. In this video, we’ll build the answer generation component inside the query\_data function. Remember, all the code will be provided at the end so you don’t have to worry about coding along with me. Ok, let’s do it!

4. Looking at the diagram of our RAG system, we've completed the first half. We vectorized a query and used it to retrieve relevant data, both of which will be included in the prompt. Now we shift our focus to engineering the prompt and generating an answer based on that prompt.

5. Sometimes this part of the RAG system is called the generator. The main purpose of the generator is to come up with a response to the query based on the context provided by the retriever. Two main components of the generator are the prompt and the generative model which generates the answer.

6. As a reminder, generative models are different from the embedding model used to create vectors. Generative models are better suited for creating human-like responses and embedding models are best suited for creating vector embeddings. Now that we have some background knowledge, let’s write the code.

7. First, let’s import the necessary packages, starting with the generative model. We’ll use GPT, but you should use the model that works best for you! Next, we’ll import the PromptTemplate, runnable passthrough, and the output parser from langchain. Don’t worry if you’re unfamiliar with these packages. I'll explain each of them as we use them.

8. Now let’s put the prompt together.

9. Below the retriever, we’ll define a template variable which we’ll use to engineer our prompt. This template will be sent to the generative model. It contains instructions on how the model should respond. For example, we state that the model should use the provided context to answer the question. And we don’t want the model to generate a response if there isn’t any context provided. If we wanted to, We could also dictate the tone or voice for the model to use. Additionally, you can describe aspects such as specificity, limitations, format, and much more. Feel free to be creative! After that, we include parameters for the context and question.

10. Finally, let's instantiate the template by using the from\_template method on the prompt template class. Then we'll pass in the template.

11. Now that we have our prompt, let’s ensure that it receives the context and question.

12. To do this, create a dictionary named retrieve. The first field in this dictionary will be “context” which holds a reference to the retriever. Since the retriever returns a list of chunks and the template expects a string, we’ll pipe a lambda function that joins each list element and separates them by two new lines.This will result in our chunks looking like multiple paragraphs. The last field in the dictionary will contain the user’s question or query. Here, we'll use runnable passthrough which allows us to pass the user’s question to the next stage. This will make more sense in a moment  when we put everything together using the langchain expression language.

13. We’re getting close to the end! So far we have our retriever and prompt in place. Now we need to send the prompt to the model.

14. For this, we’ll define a variable named LLM which holds a reference to the generative model we’re using. We’ll use the string output parser to parse the output from the LLM. This converts the raw output of the model into a structured format that is easy to use in our code.

15. With all the necessary components in place, let’s chain them together  to get our RAG system running.

16. To do this, we’ll use the langchain expression language's pipe operator. This works like the pipe operator in linux and it builds a pipeline similar to MongoDB's aggregation framework. We chain all our components together to be run as a single unit. As data moves through the chain, it gets processed and pushed to the next stage. Let’s see what this looks like in our code.

17. We’ll define a variable called rag\_chain which will hold the chain we assemble. The first part of our chain is our retrieve variable which includes the retriever along with the user’s query. Next, we pipe in the prompt which will receive the context and query from the retriever. Once the prompt is built, we pipe in the generative model that it will be sent to. The generative model will output a response which needs to be parsed, so we pipe in the parser. Lastly, we wrap our chain in parentheses which signifies that this chain is a single unit.

18. Now we use the invoke method on our chain and pass in the query. We’ll store the response in a variable called answer. We’ll finish the query\_data function by returning the answer.

19. We've made it to the end! Let’s test it now.

20. Let's ask our RAG system “What is the difference between a collection and database in MongoDB?”

21. After we run it, we see that in MongoDB  the main difference is that a database contains collections, which in turn contain documents.

22. This is cool but let’s test our prompt by asking it something unrelated to MongoDB to see what it does. Remember, we directed the model to only answer questions if context was provided.

23. To test this, let’s ask why the sky is blue.

24. Well, apparently our RAG system doesn’t know the answer which is exactly the behavior we wanted.

25. Great work! We've successfully put together a simple RAG system. Keep in mind that you're not required to use a certain framework to achieve this result. You can apply this logic anyway you want as long as you have the data, a retriever, and a generator.

26. Let’s recap what we learned.

27. First we learned that the main purpose of the generator is to respond to a query based on the context provided by the retriever. Two main components of the generator are the prompt and the generative model which creates the answer.

28. We also learned that the generator uses a generative model which is different from an embedding model.

29. Finally, we built a generator and assembled our RAG system.

30. Great job creating your own RAG system! As a next step, I'd encourage you to experiment with your own data or with the prompt to see how the results might change.
