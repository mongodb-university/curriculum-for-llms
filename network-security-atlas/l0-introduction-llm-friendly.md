---
title: Introduction
lesson_number: 0
skill: network-security-atlas
kind: video_script
word_count: 326
date_updated: 2025-08-25
learning_objectives:
  - Define Transport Layer Security (TLS) - Explain how Transport Layer Security (TLS) works and is enabled by default in Atlas.
  - Use the IP Access List - Add, remove, and manage what IP addresses can connect to your database.
  - Identify the purpose of Network Peering - Learn about how network peering offers enhanced security, improved performance, and simplified compliance by creating a private connection between your Virtual Private Cloud (VPC) and your MongoDB Atlas cluster VPC that bypasses the public internet.
  - Understand the benefits of Private Endpoints - Learn about how Private Endpoints provide resource-specific access to your Atlas clusters, creating a direct, private connection that keeps your data off the public internet.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/networking-security-atlas
---

1. Hey there! My name is `instructor_name` and I'm a `instructor_role` at MongoDB. In this skill badge, I'll show you how to secure network connections to your Atlas deployments.

2. Network security is key for protecting systems, data, and applications from unauthorized access, cyberattacks, and disruptions. It ensures the safe transmission of sensitive information across networks and guards against vulnerabilities that could compromise operations.

3. By prioritizing network security, you'll maintain trust, minimize risks, and ensure business continuity in today's connected world.

4. Atlas provides a comprehensive set of security features designed to protect your data as it travels across networks,

5. Including: Network encryption with TLS/SSL protocols IP Access Lists Network Peering And Private Endpoints These security features work together to protect your data and control access to your database environment. Throughout this course, we'll explore each of these features in depth, giving you the knowledge to implement the right solution for your specific security requirements.

6. We'll begin by investigating how to protect data in transit. You'll learn about network encryption and how Atlas implements TLS/SSL to secure all communications with your database, preventing unauthorized access to your information as it travels across networks.

7. Next, we'll explore IP Access Lists. This feature helps you control exactly which IP addresses can connect to your Atlas deployments, adding an important layer of access security to your database environment.

8. After that, we'll examine Network Peering. You'll discover how to create private network connections between your cloud infrastructure and MongoDB Atlas, enhancing both security and performance.

9. Finally, we'll conclude with Private Endpoints. This advanced feature allows you to access your Atlas clusters through dedicated private networking infrastructure, completely isolating your database traffic from the public internet.

10. In this skill, you'll learn concepts through detailed videos

11. Then, you’ll be ready to take a short skill check to demonstrate your knowledge. After passing the test, you'll receive an official Credly badge to share on LinkedIn, so you can show off your knowledge and skills. Let's get started!
