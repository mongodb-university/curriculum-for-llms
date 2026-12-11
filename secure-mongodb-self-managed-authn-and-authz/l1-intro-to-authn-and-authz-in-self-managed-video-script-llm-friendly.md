---
title: "Introduction to Authentication and Authorization"
lesson_number: 1
skill: secure-mongodb-self-managed-authn-and-authz
kind: video_script
word_count: 625
date_updated: 2025-03-06
learning_objectives:
  - Define authentication
  - Define authorization
  - Understand the difference between authentication and authorization
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-self-managed-authn-and-authz
  lesson: https://learn.mongodb.com/learn/course/secure-mongodb-self-managed-authn-and-authz/secure-mongodb-self-managed-authn-and-authz/understand-authentication-mechanisms
---

1. Have you ever considered how many different ways data in a database needs to be accessed? From analytics teams digging for insights to applications serving data to users, they all require access that's appropriate and secure. How do you ensure that this happens?

2. In this lesson, we'll define two critical concepts: Authentication and Authorization. These are key to ensure your data remains safe and accessible only to those who should have access.

3. Databases need to be accessed for many different purposes, so it's important that we verify who or what is accessing the database. Once verified, we need strict controls governing what can be accessed. This is where authentication and authorization come into the picture.

4. So, what exactly is authentication? It's the process of verifying the identity of a user trying to access the database.

5. Authentication ensures that only legitimate users can log in and interact with your data. This security measure acts as the first line of defense against unauthorized access.

6. Remember the hotel analogy? Authentication is like presenting your ID at the front desk to prove that you have a reservation. This step confirms your identity so you can check in.

7. Similarly, MongoDB offers different authentication methods from password-based authentication to modern Single Sign-On solutions. Whether you're using a self-managed setup or MongoDB Atlas, you'll encounter different authentication scenarios. For instance, with a self-managed setup, you only need to authenticate the database user. However, with MongoDB Atlas, we need to authenticate both an Atlas user, who manages access to Atlas services, and a database user, who has access to the cluster itself.

8. Now that we've discussed authentication, let's shift our attention to authorization. While authentication asks, "Who are you?" authorization answers, "What are you allowed to do?" It's the process of granting or denying users specific permissions based on their authenticated identity.

9. Once authenticated, users gain entry into the system. However, allowing every authenticated user the ability to do whatever they want isn't a smart move.

10. Granting every authenticated user unrestricted access would violate a key security concept known as the principle of least privilege. This principle recommends users receive only the permissions essential for their roles and no more. By adhering to this practice, you minimize the risk of accidental or malicious misuse of data.

11. Circling back to our hotel analogy, after you've shown your ID at the front desk and confirmed your reservation, the next step involves determining what areas of the hotel you can access. This is authorization. It's like receiving a key that grants you entry to your specific room, the gym, and maybe the pool, but not to the staff-only areas or other guests' hotel rooms.

12. In the same way, MongoDB ensures you access only the permitted areas of your database, maintaining a secure and well-ordered environment.

13. Now that we understand authentication and authorization, we can apply these concepts in our own MongoDB deployments.

14. Before we move on, let's take a moment to recap what we've learned.

15. Authentication verifies user identities, much like showing your ID to check in at a hotel.

16. Authorization controls what authenticated users can do. The best practice for authorization is to ensure users can only access the data and permissions they need for their jobs. This is similar to a hotel key that grants access only to specific hotel areas.

17. Authentication and authorization work together to help you safeguard your data and efficiently manage user permissions.
