---
title: Introduction
lesson_number: 0
skill: network-security-self-managed
kind: video_script
word_count: 299
date_updated: 2025-09-02
learning_objectives:
  - Enable TLS/SSL on a MongoDB deployment. Generate certificates and enable TLS in the mongod configuration file to secure data communication between MongoDB servers, clients, and applications.
  - Configure an IP bindings list for a MongoDB deployment. Create and configure an IP bindings list to control and restrict network connections to your deployment.
  - Create firewall rules for MongoDB deployments. Use iptables on Linux to manage both incoming traffic to your MongoDB deployment and outgoing responses from your MongoDB deployment.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/networking-security-self-managed
---

1. Hey there! My name is `instructor_name` and I'm a `instructor_role` at MongoDB. In this skill badge, I'll show you how to secure network connections to your self-managed MongoDB deployments.

2. Network security is key for protecting systems, data, and applications from unauthorized access, cyberattacks, and disruptions. It ensures the safe transmission of sensitive information across networks and guards against vulnerabilities that could compromise operations.

3. By prioritizing network security, you'll maintain trust, minimize risks, and ensure business continuity in today's connected world.

4. MongoDB offers a wide range of security features to protect your data as it moves across networks.

5. These security features work together to protect your data and control access to your database environment. Throughout this course, we'll explore several features in depth, giving you the knowledge to implement the right solution for your specific security requirements.

6. We'll begin by investigating how to protect data in transit. You'll learn about network encryption and how MongoDB implements TLS/SSL to secure all communications with your database, preventing unauthorized access to your information as it travels across networks. Once we have an idea of how TLS works, we’ll learn how to configure our MongoDB deployment to use TLS/SSL when connecting.

7. Next, we'll explore IP binding. This helps you control exactly which IP addresses can connect to your deployments, adding an important layer of access security to your database environment.

8. Finally, we will learn how to configure Firewall access, enabling traffic to flow in and out of your MongoDB database.

9. In this skill, you'll learn concepts through detailed videos and hands-on labs.

10. Then, you’ll be ready to take a short skill check to demonstrate your knowledge. After passing the test, you'll receive an official Credly badge to share on LinkedIn, so you can show off your knowledge and skills. Let's get started!
