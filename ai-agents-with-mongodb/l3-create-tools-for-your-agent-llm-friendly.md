---
title: "Create Tools for your Agent"
lesson_number: 3
skill: ai-agents-with-mongodb
kind: video_script
word_count: 1509
date_updated: 2025-05-15
learning_objectives:
  - "Create a tool that leverages MongoDB"
  - "Define what a tool is in the context of an AI agent"
audience:
  - llm
  - agents
purpose: "This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption."
mdb-learn-link:
  course: https://learn.mongodb.com/courses/ai-agents-with-mongodb
  lesson: https://learn.mongodb.com/learn/course/ai-agents-with-mongodb/ai-agents-with-mongodb/create-tools-for-your-agent
---

1. On their own, Large Language Models (LLMs) can do some amazing things. They can write essays, explain complex topics, and even generate code. They also don't always get everything right and they're limited to the information they were trained on.

2. When we build an AI agent, we provide LLMs with tools they can use to access information and perform tasks beyond their training data. In fact, you might have already seen this concept in action. Some LLMs, like Google's Gemini, already use tools by performing web searches to provide you with up-to-date information when answering your questions.

3. In this lesson, we'll explore exactly how agents use tools to enhance their capabilities. We'll also build two tools that our agent will use.

4. At their core, tools are specialized functions that extend an agent's capabilities beyond what the language model can do on its own.

5. Let's review our AI Agent diagram to see how our agents extend their reasoning capabilities with tools to achieve their goals. The tools node in our diagram highlights the tools we're building. These are specialized components that our agent can access when needed. You’ll see that we’ll be creating two tools for our AI agent.

6. Why do agents need tools? Well, while language models can generate text and reason about information they were trained on, they can't access real-time information, private data, or perform functions beyond their native capabilities. Tools bridge this gap by allowing agents to interact with external systems, data sources, and perform operations not supported by the LLM.

7. When an agent uses tools, it follows a logical process. It determines which tool is appropriate and if any are necessary. It formats the input for the tool, calls the tool, and then incorporates the response into its reasoning to generate a complete answer.

8. Many different types of tools exist in the agent ecosystem. Tools can makeAPI calls to external services, perform database queries, add in plugins to extend functionality, and perform web searches for current information. This is not an exhaustive list but it gives you a sense of the kinds of tools we can create. Our MongoDB tools in this demo follow this pattern by giving the agent access to specific data it wouldn't otherwise have.

9. We'll create two specialized tools. The first is a vector search tool that will query our MongoDB collection to find relevant information for answering questions. The second is a MongoDB Query API tool that retrieves specific documentation pages by title for summarization.

10. By implementing these tools, we'll give our agent the ability to provide accurate, up-to-date information about MongoDB that goes beyond what the language model knows on its own.

11. Now that we understand what tools are, let's build our own. For this, we'll use LangChain's `tool` decorator.

12. The `tool` decorator registers a regular python function as a tool in the LangChain ecosystem. When we decorate a function with `@tool`, LangChain automatically makes it available to the agent, along with important metadata like the function's name, description, and parameter details.

13. One important thing to note is that models will perform better if our tools have well-chosen names, clear descriptions, and properly defined schemas. This context helps the model understand when and how to use the tool effectively.

14. Let's begin by creating a component of our vector search tool. We'll create a helper function that retrieves embeddings. This function will be used to generate vector embeddings for the user's query. That way, we can perform a vector search against our data in MongoDB. To start, we define a function called `generate_embedding` that takes a string input and returns a list of floating-point numbers. Keep in mind this is just a helper function which won't be directly used by the LLM so we aren't using the tool decorator. The function creates a VoyageAI client using our API key, then calls the embed method with our text. It specifies the "voyage-3-lite" model and the "query" as the input type. Finally, it returns the first embedding from the result.

15. With the helper function complete, let's build the vector search tool.

16. Here, we've used the `@tool` decorator to craft the first tool. Remember,our function needs a clear, descriptive name and a concise description of its purpose. These elements will help the agent select the appropriate tool based on the query and expected response. We’ll name this function get_information_for_question_answering. Inside this function we start by generating the embedding for the user's query with the helper function. Next, we access the `chunked_docs` collection by retrieving the element at index one from the `init_mongodb` function and then we build an aggregation pipeline.

17. The pipeline has two stages. First, a `$vectorSearch` stage that searches for documents with embeddings similar to the query embedding. Notice how we specify the index name, the field containing embeddings, the query vector, and parameters like `numCandidates` and `limit`. Next, we have a `$project` stage that shapes the output. Here, we’re only including the document body.

18. After running the aggregation, we join all the retrieved document bodies with newlines to create a single string of context, which we then return. This means we're combining the body field of the 5 most relevant documents, as determined by the similarity function selected during indexing, concatenated into a single string. The LLM will use this context to generate a meaningful response to the user's query.

19. Now that we have the vector search tool, let's create the second tool which will query a document by the title field.

20. We'll use the `@tool` decorator again, but this time the function looks up a specific document by title. We’ll give it a descriptive name like get_page_content_for_summarization. We create a query that matches the title field to the user's input, and we use a projection to return only the document body. If a matching document is found, we return its body; otherwise, we return an error message. Keep in mind that this is a find command so the field needs to be an exact match to return anything. In our case, each title is unique but that is something you may have to consider and plan accordingly for. With this tool, our agent will receive a full page of MongoDB documentation which it will summarize to answer a user's query.

21. With these two tools, our agent will be able to both search for relevant information across the documentation and retrieve specific pages for summarization.

22. Now that the tools are complete, let's use them! We'll need to update the main function to test each tool with a few example queries. The first thing we’ll add is a list called `tools` that contains the two functions. This list will be crucial later when we integrate the tools with the agent's prompt template.

23. To test the tools, let's call each one directly with sample queries. We'll use the vector search tool to ask about MongoDB backup best practices. With the document query tool, we'll request the content from a page with the title "Create a MongoDB Deployment".

24. These direct tool invocations allow us to quickly check that the tools are working before we integrate them with the agent's decision-making process. We can check that the vector search is finding relevant content and that the document lookup is retrieving the correct pages.

25. When we run this code, we'll see substantial output from both tools. The vector search tool provides five of the most relevant documents about MongoDB backup best practices, pulling from various documentation chunks. The document retrieval tool returns the full content of the "Create a MongoDB Deployment" page.

26. This confirms that both tools are working for demonstration purposes, but proper testing is required for production environments.

27. Now, let's clean up the main function by removing the tool calls. In the next lesson, we'll integrate these tools into the agent's decision-making process, so we want to leave the main function ready for that next step.

28. Great job! Let's recap what we've learned in this lesson. We started by understanding what tools are - specialized functions that extend an agent's capabilities beyond what the language model can do on its own. We saw that tools can take many forms, from API calls to database queries.

29. We then explored how to create tools using LangChain's @tool decorator, which registers regular Python functions into tools that an agent can use. We built two specific tools: First, we made a vector search tool that finds relevant information in our chunked_docs collection based on the user's query. The response from this tool will help the agent answer questions about MongoDB. Second, we created a document retrieval tool that fetches complete documentation pages by title. This tool will help our agent to summarize entire pages of the MongoDB documentation.

30. We also learned the importance of providing good names, descriptions, and parameter definitions for tools to help the agent understand when and how to use them.

31. By building tools, we've taken a significant step toward creating an agent. Our agent will access and use information beyond what's contained in the language model itself. This is a key capability that makes AI agents powerful and useful.
