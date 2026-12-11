---
title: "Introduction"
lesson_number: 0
skill: memory-for-ai-applications-with-mongodb
kind: video_script
word_count: 441
date_updated: 2026-02-20
learning_objectives:
  - "Explain why AI applications require memory systems and distinguish between short-term memory (conversation context within a session) and long-term memory (persistent knowledge across sessions), including appropriate use cases for each type."
  - "Design and implement both short-term and long-term memory using MongoDB as the memory store to maintain conversational context, improve response coherence, and enable AI applications to remember user preferences and past interactions across multiple sessions."
  - "Explain the advantages of MongoDB's unified platform for reducing architectural complexity in AI memory storage and retrieval."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/memory-for-ai-applications
---

1. Think about the last time you walked into your favorite coffee shop and the barista not only remembered your name, but exactly how you liked your drink and how your big presentation went last week. That's more than just good service. It's a relationship built on memory. Without that same ability to remember, your AI application is stuck in a digital "Groundhog Day," forgetting who you are the moment a session ends

2. Hi, I'm `instructor_name`, and I'm a `instructor_role` at MongoDB. In this skill for Memory for AI Applications with MongoDB, we are going to break that cycle by focusing on how memory works across AI applications, not just chatbots. You will see how solid memory patterns let you move beyond simple, forgetful chatbots and start building truly intelligent agents that learn, adapt, and actually get to know their users over time.

3. We're going to start by stripping things back to the basics to understand what "memory" actually means in AI applications and why it's important.

4. I'll show you why an LLM's context window might seem like a convenient place to dump everything, but in practice it drives up cost and latency and can even increase hallucinations. Building a real memory layer, including agent memory systems, changes the game. From there, we'll get our hands dirty with the technical side of things using LangGraph and MongoDB.

5. I'll walk you through how to handle the immediate "short-term" memory. This is the stuff an agent needs to remember to get through a single conversation, and we manage that using things like checkpoints.

6. After that, we'll move into the real powerhouse which is long-term memory.

7. You'll learn how to use the MongoDB Store to save information across different days, weeks, or even months, allowing your agent to recall personal details or past decisions just like that barista at the coffee shop.

8. We'll also dive into the "how" of retrieval. This involves using semantic search so your agent doesn't just store data, but actually understands which memories are relevant to the conversation happening right now.

9. We'll even touch on advanced topics, like how multiple agents can share a "brain" through shared memory and how to keep that memory clean and organized so it doesn't become a cluttered mess of old data.

10. By the end of this skill, you will know how to design memory for AI applications and use it to build agents that build a history with their users. So, if you're ready to stop building tools that forget and start building agents that remember, let's get into it.

11. Once you've learned this content, you'll be ready to apply your new skills by earning the Memory for AI Applications with MongoDB skill badge.

12. It's more than a digital badge you can share on LinkedIn. It's proof of your ability to design and implement memory systems for AI applications using MongoDB, moving beyond basic chat interfaces to build agents that maintain state and user context over time.
