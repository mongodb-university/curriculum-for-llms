---
title: "Authorization in Atlas"
lesson_number: 3
skill: secure-mongodb-atlas-authn-and-authz
kind: video_script
word_count: 1358
date_updated: 2025-03-19
learning_objectives:
  - Explain what authorization is
  - Understand what role based access is and how it relates to Atlas
  - Assign an Atlas user both an org and project role
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-atlas-authn-and-authz
  lesson: https://learn.mongodb.com/learn/course/secure-mongodb-atlas-authn-and-authz/secure-mongodb-atlas-authn-and-authz/implement-secure-authentication-and-authorization
---

1. Once someone has authenticated, they can access resources within the system. This is where authorization comes into play. We should authorize users to access only the resources they need to perform their jobs.

2. In this lesson, we'll learn authorization in Atlas focusing on role-based access control, common Atlas user roles, and demonstrate how to assign permissions to a new Atlas user.

3. Authorization is the process of determining the resources that a user can access and actions they can take in the system.

4. To do this, we use Role-Based Access Control, or RBAC. RBAC is a method for restricting system access to authorized users based on their roles. With RBAC, you can assign users to roles that have specific privileges, clearly defining the exact actions permitted, such as reading or writing data. It's similar to how employees in a company have job titles with defined responsibilities.

5. For example, in a project team, you might have roles like 'Developer', 'Tester', and 'Project Manager'. Each role has distinct permissions, ensuring that users can only perform the tasks relevant to their role. In MongoDB, Role Based Access Control is crucial in defining what actions users can take, such as viewing logs, managing clusters, or billing activities.

6. But remember, in Atlas, we have Atlas users and database users, each with their own set of roles and privileges.

7. Atlas users are part of the control plane. They're individuals who manage and configure the Atlas environment. Database users are part of the data plane, they interact directly with the databases themselves. For this lesson, we'll concentrate on Atlas users. We'll revisit database users later on.

8. In Atlas, an organization is the top-level entity where you manage groups of Atlas users and projects. Administrative tasks, billing, and user management take place within an Atlas organization.

9. Atlas organizations consist of various roles, such as: Organization Owner, Billing Admin, Member, Plus many more.

10. Beyond the organizational level roles and privileges, we have project level roles and privileges. Projects inherit overarching privileges from the organization, but give project users the ability to tailor an environment for a specific application.

11. Inside each organization, you can have multiple projects, and each project can have its own set of roles and privileges. Projects have various roles, such as Project Owner, Project Data Access Admin, Project Data Access Read Only, and Project Cluster Admin.

12. While this is not an exhaustive list, it gives you a sense of the kinds of built-in roles available. If you want a more comprehensive list of all the built-in roles, you can check out the Atlas documentation. Now, let's take a moment to examine each of these roles to see the privileges they have.

13. Starting with the Organization Owner which manages everything from organization settings to billing, as well as the users and projects within, providing full administrative control.

14. Another role is the Organization Billing Admin, who is focused specifically on financial matters, managing billing details and payment methods, but they don't have the authority to change other settings or projects.

15. Meanwhile, an Organization Member has a more limited scope of access. They can view organization details, but their administrative privileges are more restricted. This means they can't create, modify, or delete clusters, nor can they manage user access.

16. Next, let's shift our attention to the project roles to see what they are able to do. The Project Owner has full access to manage the project. This means you can handle everything from configuration to user management. You have the power to create, modify, and delete clusters, as well as set up monitoring, alerts, and backups. You can also establish integrations, access logs and auditing tools, and add database users to the project.

17. In addition to these responsibilities, the Project Owner role provides access to tools like Data Explorer, allowing read and write operations, and Observability tools such as the Query Profiler, which help users analyze data efficiently. You can choose to disable these tools through organizational settings if needed.

18. Similarly, the Project Data Access Admin grants full access to Data Explorer allowing users to manage databases, collections, indexes, and documents within the UI. Additionally, it provides access to observability tools such as the Performance Advisor, Query Profiler, and Real-Time Performance Panel.

19. On the other hand, the Project Data Access Read Only role is limited to viewing databases, collections, and indexes via Data Explorer and Observability tools. They can view documents within the UI tools, but not via the Admin API.

20. Project data access roles are designed to offer different levels of access to the Data Explorer, enabling users to receive permissions customized to their specific requirements. This ensures that each team member has the appropriate level of access needed for their role. Beyond the Data Explorer, certain roles also focus on managing cluster operations.

21. For instance, the Project Cluster Admin has the ability to pause, edit, and resume clusters within the project. They can't create new clusters though since that goes beyond their permissions.

22. In summary, organization roles pertain to the management and high-level administration of the entire Atlas organization, encompassing all its users and projects. These roles focus on broad responsibilities, like billing and user access management, across the organization.

23. On the other hand, project roles are specific to individual projects and center around managing resources and activities within a particular environment.

24. It's important to note that these roles are hierarchical. Higher-level roles in the organization have overarching permissions that can affect multiple projects, while project-specific roles are more focused and restricted in scope.

25. That was a lot of information, but let's shift our attention to the practical side of things: adding a user to our Atlas organization and assigning both organization and project roles. This is a key step in ensuring that users have the appropriate permissions tailored to their responsibilities.

26. For this, we'll be using the Atlas Admin API which requires you to generate API keys prior to using it. Next, we need to set our header information. We'll specify the API version to ensure the response is compatible with our expectations—details can be found in the Atlas Admin API documentation. Additionally, we'll indicate the format of the data we're sending. After that, we specify a POST request to the org users endpoint. For this, we need to provide the orgId that we want to invite the user to.

27. Next, we add a payload with the information needed to invite a user. We start with the roles we want to grant the user for both the organization and project. You may have noticed that it says group instead of project. For the Admin API, projects are known as groups. We have to specify the id of the group we want the user to have access to along with their role within the group. Here, we're making this user a Cluster Admin on the project listed here. After that, we assign an organization role to the user. This user will be assigned member status. This means they're part of the organization, but they can only view the projects they've been added to. Finally, we provide a username which needs to be a valid email address.

28. Once we run this, it sends an email to the user with an invitation to the organization. If the user doesn't have an account they'll be guided through the account creation process. Once complete, they'll be added to the organization.

29. Awesome work. Let's briefly recap what we learned.

30. We started by understanding the importance of authorization in safeguarding resources by providing users only the access they need to perform their duties.

31. Role-Based Access Control (RBAC) allows us to do this by granting users privileges and permissions based on their role.

32. Atlas comes with many built in roles we can leverage for RBAC and in this video we focused on the Atlas user. At the organization level, built in roles can manage users, billing, and set organization wide policies. At the project level, project roles can adapt the environment for specific applications by managing users, cluster settings, and monitoring performance.

33. Finally, we showed you how to add a user to an Atlas organization and specific project with the Atlas Admin API.
