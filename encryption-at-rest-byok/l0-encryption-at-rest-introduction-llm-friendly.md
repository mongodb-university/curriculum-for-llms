---
title: Encryption at Rest, Introduction
lesson_number: 0
skill: encryption-at-rest-byok
kind: video_script
word_count: 402
date_updated: 2025-08-19
learning_objectives:
  - Identify and implement MongoDB's encryption at rest solutions
  - Enable Encrypted Storage Engine in Enterprise Advance deployments
  - Configure Encrypted Storage Engine using Cloud Key Management System (KMS) integration in MongoDB Atlas
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/encryption-at-rest
---

1. Welcome! My name is `instructor_name` and I'm a `instructor_role` at MongoDB. In this skill badge, I'll show you how encryption at rest can help protect your data. Let's take a moment to set the stage for why we need encryption at rest.

2. When we store our data it's saved to a disk on a server. If our app leverages the cloud, the data is likely spread across multiple data centers across the world.

3. But what if someone physically steals the server or if another tenant in the same data center gains unauthorized access to the data stored on the server's disk?

4. Although data centers are typically secure environments, it is crucial to safeguard our data against potential threats like these. One of the most effective strategies to mitigate such risks is to implement encryption at rest.

5. Whether you are using Atlas or managing MongoDB on your own, we have you covered.

6. With MongoDB Atlas, encryption at rest is enabled by default, ensuring that your data is automatically protected without any extra configuration. Additionally, the opportunity to Bring Your Own Keys or BYOK gives you enhanced control and governance over your data, adding an extra layer of security tailored to your needs.

7. Meanwhile, for MongoDB Enterprise Advanced deployments, Encryption at Rest focuses on providing configurable encryption options directly at the storage level, allowing you to customize how your data is protected based on your specific requirements.

8. Throughout this skill badge, we'll learn more about how encryption at rest works in MongoDB and how we can implement it.

9. To start off, we'll explore the key benefits of encryption at rest. We'll take a closer look at the different types of encryption at rest, with a focus on the specific approach MongoDB uses. Additionally, we'll examine how encryption at rest differs between MongoDB Atlas and self-managed deployments.

10. After that, we'll focus on MongoDB Atlas and investigate how we can set up encryption at rest to use a bring your own keys approach.

11. Then, we'll learn how to enable encryption at rest using a server that is compliant with the Key Management Interoperability Protocol or KMIP in a MongoDB Enterprise Advanced deployment.

12. In this skill, you'll learn concepts through detailed videos and hands-on labs.

13. Then, you'll be ready to take a short skill check to demonstrate your knowledge. After passing the test, you'll receive an official Credly badge to share on LinkedIn, so you can show off your knowledge and skills. Let's get started!
