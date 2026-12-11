---
title: "Introduction"
lesson_number: 0
skill: secure-mongodb-atlas-authn-and-authz
kind: video_script
word_count: 519
date_updated: 2025-03-06
learning_objectives:
  - Differentiate Between Atlas and Database Users. Understand how authentication differs between Atlas users and database users, and configure appropriate access levels for each.
  - Implement Secure Authentication and Authorization. Configure authentication mechanisms and apply role-based access control (RBAC) to ensure secure user management in MongoDB Atlas.
  - Manage Database User Roles and Privileges.Assign organization, project, and database-level roles, enforce the principle of least privilege, and create custom roles to control access to sensitive data.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-atlas-authn-and-authz
---

1. Welcome! My name is `instructor_name`, and I'm a `instructor_role` at MongoDB. I am excited to guide you through this skill on "Secure Connection Management in MongoDB Atlas." Here, you'll learn essential skills to secure your Atlas deployments by enforcing authentication and authorization.

2. Understanding these concepts is crucial for any developer, as they are foundational for application security. By mastering authentication and authorization in MongoDB, you'll be able to protect sensitive data and implement best practices in user management and access control. This knowledge will enable you to confidently and efficiently build robust and secure systems.

3. As developers, we come across these two terms frequently. We also use authentication and authorization in many facets of our lives.

4. Imagine you're booking a hotel room. When you check in at the front desk, you need to provide an ID that matches your reservation. This process is a form of authentication—it verifies your identity.

5. Once your ID is confirmed to match the booking, you're authenticated and given a key card which authorizes you to access your room. If you try to use your key card to open a different room, it won't work because you are not authorized to enter any other room. Authorization grants a user permissions for accessing resources and performing actions.

6. Now, consider the hotel's cleaning staff. They have broader access privileges. Since it's their responsibility to keep the hotel rooms clean, they can enter every guest room. However, their authorization doesn't include access to a guest's safe. This illustrates how authorization works by granting varying levels of access.

7. Using both authentication and authorization, the hotel ensures that guests, their belongings, and staff are safe and satisfied.

8. We can apply these same principles to MongoDB Atlas deployments. We'll cover what you need to know about authentication and authorization within Atlas.

9. Let's start off by taking a closer look at what authentication and authorization means for our Atlas deployments.

10. After that, we'll explore concepts about the control plane and data plane, along with various authentication options available in Atlas. We'll also dive into different use cases for each option, so you can choose the most suitable authentication method for your Atlas deployments.

11. Next, we'll move on to authorization for Atlas users. Here, we'll learn about Role Based Access Control and how it's used for Atlas and database users.

12. Finally, we'll shift our attention to authorization for the database user and discover how to create and assign roles.

13. In this skill, you'll learn concepts through detailed videos and hands-on labs.

14. Then, you'll be ready to take our short skill check to demonstrate your knowledge. After passing the test, you will receive an official Credly badge to share on LinkedIn to show off your newly acquired knowledge and skills. Let's get started!
