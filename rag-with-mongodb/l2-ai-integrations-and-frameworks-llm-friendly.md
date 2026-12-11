---
title: AI Integrations and Frameworks
lesson_number: 2
skill: rag-with-mongodb
kind: video_script
word_count: 676
date_updated: 2024-07-01
learning_objectives:
  - Understand how AI Integrations and frameworks can benefit us when creating AI centric applications.
  - Define what LCEL is.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link: 
  course: https://learn.mongodb.com/courses/rag-with-mongodb
  lesson: https://learn.mongodb.com/learn/course/rag-with-mongodb/rag-with-mongodb/identify-rag-architecture?page=2
---

1. Building a RAG system involves combining various components, such as search solutions, data storage systems, and different types of models. We now have powerful tools that streamline the integration of these elements, making the development of AI-powered applications more straightforward.

2. In this video, we’ll check out some integrations and frameworks that can make it easier to put all of these components together as you build a RAG system with Atlas Vector Search.

3. Keep in mind that this is not going to be an exhaustive list. Atlas Vector search is highly extensible and can meet you anywhere your needs are. If fully managed services or frameworks aren’t your thing, you can always build your own home-grown solution. With that said, let’s get started.

4. Building any kind of application requires a substantial amount of infrastructure, and AI apps are no different

5. If you want to skip all the setup, you can use a fully managed service like Amazon Bedrock. Amazon Bedrock makes it easy to use popular models while also providing the necessary security and privacy for your systems.

6. To use Amazon Bedrock with MongoDB Atlas, we set up  Atlas as a knowledge base.

7. A Knowledge Base is a repository that stores and organizes data, so it's easy to retrieve information that models use to generate responses. We just need to direct Amazon Bedrock to our data sources, such as an S3 bucket filled with PDFs. It consumes this data, creates chunks and embeddings, then securely stores everything in Atlas.

8. Once this is set up, we create a Bedrock agent that uses the knowledge base to perform specific tasks. To learn more about how to use Amazon Bedrock with Atlas, check out the MongoDB docs.

9. Now, let's talk about some of the frameworks we can use.

10. As a developer, chances are you've used frameworks before. Maybe you've harnessed a frontend framework like React. Or, if you've worked in backend development, you've likely used something like Express. AI frameworks are similar. They come bundled with a toolkit and functionalities designed to simplify the development process.

11. Several of these frameworks have support  for Atlas, including Microsoft Semantic Kernel, LlamaIndex, and Langchain.

12. If you're interested in learning more about Semantic Kernel or LlamaIndex, check out the MongoDB docs or devcenter tutorials. In this unit, we're going to use the Langchain framework to build our own RAG application.

13. Langchain lets us easily connect the components of a RAG system, such as the retriever and answer generator, using chains. Like  aggregation pipelines in MongoDB, these chains consist of a series of interconnected tasks that process and transform data step by step.

14. We can connect multiple chains in a declarative manner using the langchain expression language or LCEL for short.

15. Now that we know a little about langchain, let’s set up our python project by installing langchain and some other packages we’ll use. Keep in mind, langchain has support for multiple languages.

16. To set up our environment, let's use **pip3** to install the following libraries: First up, we'll install **Langchain**, **Langchain\_community**, and **Langchain\_core**. These packages give us access to Langchain's features. Next we install **Langchain\_openai**, so we can use models from OpenAI. After that, we'll add **Langchain\_mongodb** and **Pymongo** to our toolkit, so we can use Atlas as our data store and vector search solution. Finally, we’ll install **pypdf** to make it easy to work with pdfs.

17. Don’t worry if you're feeling a little lost with all the packages we just installed. It'll all start to make sense once we begin putting the RAG system together.

18. Before we move on, let’s take a moment to recap what we’ve learned.

19. First, Atlas vector search can be used with many integrations and frameworks.

20. Then we learned that Amazon Bedrock is a fully managed service you can use to create a RAG system with Atlas vector search as a knowledge base.

21. On the other hand, you can use a framework such as: Microsoft Semantic Kernel, LlamaIndex, or Langchain.

22. If those don’t work for you, you can always build your own solution.

23. In this unit, we'll use langchain python libraries. So we installed a few dependencies for this project.

24. Now that we have everything installed, let’s prepare our data in the next video.
