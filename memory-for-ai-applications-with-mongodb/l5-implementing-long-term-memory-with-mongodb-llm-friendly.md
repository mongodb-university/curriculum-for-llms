---
title: "Implementing Long-Term Memory with MongoDB"
lesson_number: 5
skill: memory-for-ai-applications-with-mongodb
kind: video_script
word_count: 1499
date_updated: 2026-02-26
learning_objectives:
  - "Set up MongoDB vector store for long-term memory storage and retrieval."
  - "Create memory tools that save and retrieve information across threads."
  - "Demonstrate how long-term memory persists across different conversations."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/memory-for-ai-applications
  lesson: https://learn.mongodb.com/learn/course/memory-for-ai-applications/memory-for-ai-applications/implementing-long-term-memory-in-ai-applications
---

1. By now, you should be familiar with how to implement a short-term memory solution with checkpointers to keep our context state within a conversation intact. But that only helps us in a single conversation with our agent. Wouldn't it be nice to be able to start a new conversation about a different topic but have the agent be able to recognize your preferences from past interactions? That's what we're going to do today!

2. In this video, we'll implement long-term memory using MongoDB. First, we'll set up a MongoDB vector store for long-term memory storage and retrieval. Next, we'll create memory tools that save and retrieve information across threads, giving our agents the ability to remember users across conversations.

3. For long-term memory, we need two things: a place to store memories, and a way to find them by meaning. That's where MongoDB and Voyage AI come in. Our setup has three components: MongoDB for storage, Voyage AI for embeddings, and LangGraph's MongoDBStore to tie them together. Let's look at each one.

4. MongoDB Vector Search gives us native vector similarity search without needing a separate vector database. We can store both the structured memory metadata and the vector embeddings in one unified data platform. Voyage AI provides state-of-the-art embedding models optimized for semantic understanding. When we save a memory like "I love Italian food," Voyage AI converts it to a vector. Later, when the user asks "What kind of cuisine do I like?", we convert that query to a vector and find memories with similar meaning even though the words are completely different.

5. The MongoDBStore from LangGraph ties it all together. It handles embedding generation and storage automatically, so we can focus on building the agent logic. Together, these three components give us long-term memory with semantic retrieval.

6. We're going to configure all three components in order: the Voyage AI embedding model, the vector search index, and the store connection so by the end of this section we'll have working memory tools.

7. First, we need a few new packages. We import `MongoDBStore` and `create_vector_index_config` from LangGraph for storage and configuring the vector index. `VoyageAIEmbeddings` handles our embedding model. The @tool decorator turns function's docstring into the tool's description, helping the model decide when to call it and enabling us to define memory tools, while get_config gives us access to the user ID at runtime.

8. Next, we configure the embedding model and vector search. We're using Voyage AI's `voyage-4` model, which produces 1024-dimensional vectors by default. The create_vector_index_config function configures our 1024-dimensional vector search index to use dot product similarity on the content field.

9. Next, we create the store itself. We connect to MongoDB, specify a database and collection for our memories, and create the `MongoDBStore` with our index configuration. MongoDB Atlas will use this configuration to enable semantic retrieval through vector search.

10. With that, we have a connection to our MongoDB database and a place to keep our memories. But, we need a way to tell our agent to store the memories, and how to retrieve them.

11. For that, we'll first need to create a tool that saves memories to the MongoDBStore. Inside our save memory function, we use `get_config()` to access the current user ID from the runtime configuration. The key line is `store.put()`. We pass a namespace, key, and a value as the three arguments. The namespace `("user", user_id, "memories")` organizes memories by user. This tuple structure ensures each user's memories are isolated, meaning Sarah's memories won't mix with Mike's. The key is a unique identifier for each memory, and the value contains the actual content. When we call `store.put()`, MongoDBStore automatically generates an embedding for the content and stores everything in MongoDB.

12. Saving memories is only half the story. We also need a way to retrieve them.

13. This tool takes a query string and searches for relevant memories. Again, we get the user ID from the configuration and construct the same namespace tuple. The magic happens in `store.search()`. This method converts the query to a vector using our VoyageAI embedding model, then performs a vector search in MongoDB. It returns the top 5 most semantically similar memories. Next, if we find results, we format them as a bulleted list. If not, we return a message saying no relevant memories were found. The agent uses this information to personalize its responses.

14. Now let's create an agent that uses both short-term and long-term memory.

15. In our example, the system prompt instructs the agent how to use its memory tools. When a message arrives, it should first check for existing memories, then use them to personalize responses, and finally save any new information worth remembering.

16. In the `create_agent` call, we pass our two memory tools in the `tools` parameter. We also include the `checkpointer` from our short-term memory setup. If you need a refresher on the checkpointer, feel free to revisit our video on implementing short-term memory. This gives us the complete picture: the checkpointer handles conversation history within threads, while the memory tools handle persistent facts across threads.

17. The agent decides autonomously when to call these tools. If a user says "My name is Sarah," the agent recognizes this as important information and calls `save_memory`. If a user asks "Do you know my name?", the agent calls `retrieve_memories` to check.

18. This is the power of combining tools with a well-crafted system prompt. The agent learns when and how to use its memory capabilities.

19. Let's see long-term memory in action. We'll start with Sarah in thread-1: Sarah introduces herself and mentions she's learning MongoDB. The agent recognizes this as important information and automatically calls `save_memory` to store it in her namespace. Now here's where long-term memory shines. Let's start a completely new thread: In thread-2, Sarah asks if the agent remembers her name. The agent calls `retrieve_memories`, searches her namespace, and finds the memory we saved earlier. It responds correctly even though this is a brand new conversation thread.

20. This is the key difference from short-term memory. With only the checkpointer, thread-2 would have no knowledge of thread-1. But with long-term memory, facts persist across all threads. The agent can remember Sarah no matter which thread she's in.

21. Long-term memory works across threads, but what about across users? Let's introduce Mike: Mike introduces himself and his interests in thread-3. The agent saves his information to Mike's namespace, completely separate from Sarah's. Now let's test cross-thread retrieval for Mike: In thread-4, Mike asks what the agent knows about him. The agent searches his namespace and retrieves his memories correctly. Cross-thread memory works for Mike too. But the critical test is whether we have achieved user isolation.

22. Mike asks about Sarah. The agent searches, but it only searches Mike's namespace. Sarah's memories exist in the database, but Mike can't access them. The namespace structure ensures complete user isolation. This is important for production systems. Users trust that their personal information will remain private. The namespace tuple `("user", user_id, "memories")` helps maintain this isolation.

23. Let's step back and visualize the complete memory architecture we've built.

24. Short-term memory uses the checkpointer. It stores conversation history within a single thread. When Sarah talks in thread-1, the checkpointer saves each message exchange. If she leaves and comes back to thread-1, the conversation continues seamlessly. But thread-2 is a fresh start—the checkpointer keeps the different threads isolated.

25. Long-term memory uses the store and memory tools. It stores facts across all threads. When Sarah shares her name in thread-1, the `save_memory` tool stores it in her namespace. When she asks about it in thread-2, `retrieve_memories` finds it through vector search.

26. Both systems use namespaces to ensure user isolation. Sarah's data stays in Sarah's namespace. Mike's data stays in Mike's namespace. Neither can access the other's memories.

27. Together, we have a working memory system. The checkpointer handles the conversation flow and the MongoDBStore handles the persistent facts. One agent, two memory systems, working in harmony.

28. This is a very simple example, but it highlights the kinds of capabilities we can give our agents. Whether we're building a single virtual agent or a multi-agent workflow, memory enables them to complete complex multi-step processes and continuously learn and adapt to their environment.

29. Fantastic work! In this lesson, we implemented long-term memory using MongoDB's vector search capabilities. We set up MongoDBStore with VoyageAI embeddings, enabling semantic retrieval. We created `save_memory` and `retrieve_memories` tools that the agent uses autonomously. And we demonstrated cross-thread persistence: Sarah's name, saved in thread-1, was retrieved in thread-2.

30. We also confirmed that our user's memories were kept in isolation. We now have both short-term and long-term memory working together. The checkpointer maintains conversation flow within threads. The MongoDBStore maintains persistent facts across threads. Together, they create agents that truly remember. You can now build AI systems that store user-specific facts in MongoDB and retrieve them across any conversation, no matter how many threads.
