---
title: "Introduction"
lesson_number: 0
skill: secure-mongodb-self-managed-authn-and-authz
kind: video_script
word_count: 414
date_updated: 2025-03-28
learning_objectives:
  - Understand Authentication Mechanisms. Configure and differentiate various authentication options, including LDAP, Kerberos, x.509 certificates, and password-based authentication.
  - Configure Authentication and Authorization. Implement authentication mechanisms and enforce role-based access control (RBAC) for secure user management.
  - Manage Database Users and Custom Roles. Assign roles and privileges, create custom roles, and apply least privilege principles to control access.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-self-managed-authn-and-authz
---

1. Welcome! My name is `instructor_name`, and I'm a `instructor_role` at MongoDB. I am excited to guide you through this skill on securing your self-managed MongoDB instance. Here, you'll learn essential skills to secure your MongoDB deployments by enforcing authentication and authorization.

2. Understanding these concepts is crucial for any developer, as they are foundational for application security. By mastering authentication and authorization in MongoDB, you'll be able to protect sensitive data and implement best practices in user management and access control. This knowledge will enable you to confidently and efficiently build robust and secure systems.

3. As developers, we come across these two terms frequently. We also use authentication and authorization in many facets of our lives.

4. Imagine you're booking a hotel room. When you check in at the front desk, you need to provide an ID that matches your reservation. This process is a form of authentication—it verifies your identity.

5. Once your ID is confirmed to match the booking, you're authenticated and given a key card which authorizes you to access your room. If you try to use your key card to open a different room, it won't work because you are not authorized to enter any other room. Authorization grants a user permissions for accessing resources and performing actions.

6. Now, consider the hotel's cleaning staff. They have broader access privileges. Since it's their responsibility to keep the hotel rooms clean, they can enter every guest room. However, their authorization doesn't include access to a guest's safe. This illustrates how authorization works by granting varying levels of access.

7. Using both authentication and authorization, the hotel ensures that guests, their belongings, and staff are safe and satisfied.

8. We can apply these same principles to MongoDB deployments. We'll cover what you need to know about Authentication and Authorization in MongoDB.

9. Let's start off by taking a closer look at what authentication and authorization means for MongoDB deployments.

10. After that, we'll explore the different authentication methods available for database users. We'll also investigate the use-cases for each method.

11. Finally, we'll move on to authorization for database users. Here, we'll learn about Role Based Access Control and how it's used in MongoDB.

12. This skill will introduce concepts through detailed videos and hands-on labs.

13. Then, you'll be ready to take our short skill check to demonstrate your knowledge. After passing the skill check, you'll receive an official Credly badge to share on LinkedIn. That way you can show off your newly acquired knowledge and skills. Let's get started!
