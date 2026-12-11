---
title: Introduction
lesson_number: 0
skill: rag-with-mongodb
kind: video_script
word_count: 559
date_updated: 2025-02-12
learning_objectives:
  - Identify the Architecture of a RAG Application
  - Describe Chunking Strategies
  - Create a RAG Application
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/rag-with-mongodb
---

1. Welcome! For this skill, we’ll learn how to use Atlas Vector Search to create a RAG or Retrieval Augmented Generation system. RAG is a well-known technique used to contextualize responses that we now expect from chatbots and similar apps.  My name is `instructor_name`. `instructor_2_name` and I will guide you through this skill badge.

2. If you've been on the internet in the past decade, you've likely interacted with a chatbot in some capacity. Whether it's for customer service or one that your friends added to a group chat, chatbots have become ubiquitous. It seems there's a chatbot for every use case.

3. As artificial intelligence undergoes significant advancements, it's fostering the evolution of more complex and refined chatbots. AI-powered chatbots are becoming a popular tool for interacting with customers, enhancing user experience with higher efficiency and personalized responses.  Even here at MongoDB, we've begun to leverage these capabilities with the release of our chatbot which answers questions about MongoDB.

4. But how does something like the MongoDB docs chatbot differ from ChatGPT? Good question!

5. The backbone of the docs chatbot and similar applications is Retrieval Augmented Generation or RAG for short. RAG is a natural language processing technique that enables us to provide context to the LLM so it can generate better responses. The responses  use our specific data, including our documentation and MongoDB University video scripts (like the one used for this video) so they're grounded in reality

6. While chatbots are a common implementation of RAG, RAG systems are not only used for chatbots. RAG is a game-changer in any task where providing  the right information to an LLM can make the result smarter and more precise. We use RAG to increase accuracy, no matter what the task is.

7. Don't worry if this is new to you! We'll start from scratch and explore what RAG is by building a simple application that answers questions using content from "The Little Book of MongoDB".

8. To do this, we'll first learn what RAG is and how it works.

9. Next, we'll take a moment to learn about different AI Integrations and frameworks available to help us create a RAG application.

10. Then, we'll learn how to prepare our data for the RAG application. This involves identifying data sources, sanitizing the data and splitting it into chunks, generating embeddings and finally ingesting the data into MongoDB.

11. After that, we'll implement the retrieval component of our RAG app, which takes advantage of Atlas Vector Search.

12. Finally, we'll implement the component that generates answers based on the question and context provided.

13. By the end of this skill you'll understand how RAG works and how you can leverage it in your own application. You'll also have a working RAG example that you can reference when you begin building your own GenAI applications.

14. You'll also have plenty of opportunities to practice what you learned by completing labs that present real-world scenarios. This way, you'll build your knowledge and get comfortable with the software at the same time.

15. When you’re finished, you'll be ready to put your new skills to the test! To earn your badge, simply complete all the related content, and then take the short skill check at the end. After passing it, you'll receive an official Credly badge via the email you provided. Be sure to share your badge on LinkedIn to show off your new skills! Let's get started!
