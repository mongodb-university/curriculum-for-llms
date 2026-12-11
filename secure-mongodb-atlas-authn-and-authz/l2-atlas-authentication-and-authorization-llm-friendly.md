---
title: "Atlas Authentication and Authorization"
lesson_number: 2
skill: secure-mongodb-atlas-authn-and-authz
kind: video_script
word_count: 1330
date_updated: 2025-03-19
learning_objectives:
  - Explain the difference between Atlas and DB users
  - Understand the different authentication mechanisms available in Atlas
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-atlas-authn-and-authz
  lesson: https://learn.mongodb.com/learn/course/secure-mongodb-atlas-authn-and-authz/secure-mongodb-atlas-authn-and-authz/differentiate-between-atlas-and-database-users?page=2
---

1. In an era where data breaches make headlines, mastering authentication is your first line of defense in securing your MongoDB Atlas deployments. Atlas offers numerous options to safeguard your data.

2. In this lesson, we'll explore authentication within Atlas, distinguish between Atlas users and database users, and investigate the various methods available for authentication for both types of users.

3. To interact with Atlas database services, users have to authenticate their identity.

4. Whether it's through simple username-password combinations or advanced federated authentication, Atlas ensures that your database access is secure and reliable.

5. Understanding the roles within MongoDB Atlas is crucial for effective management and security. Let's begin by focusing on two core components - the control plane and the data plane.

6. Within Atlas, the control plane is the administrative layer responsible for managing your Atlas environment.

7. This includes setting up and configuring clusters, managing organizational settings, and implementing security protocols.

8. Atlas users handle these tasks. By keeping the control plane distinct from the data plane, Atlas allows for a structured and secure way to administer your overall database environment.

9. The data plane, on the other hand, is the layer focused on accessing and interacting with data, databases, collections, and documents stored in Atlas clusters. Database users oversee management of the data plane.

10. By defining the data plane separately, database users can have focused permissions that grant them necessary access to perform their roles.

11. Together, these planes create a comprehensive system where you have clear boundaries of responsibility and access, ensuring security and operational efficiency within MongoDB Atlas.

12. Given this, there are different authentication methods for the control plane and data plane.

13. For Atlas users, authentication can be accomplished with a username and password paired with multi-factor authentication for added security. Alternatively, you can leverage Single Sign-On (SSO) to integrate with popular platforms, like GitHub or Google.

14. Often your organization requires a more integrated approach. For this you can set up federated authentication. This allows you to connect with your preferred identity provider, such as Okta or Microsoft Entra ID, to ensure seamless access for your team. For a full list of supported identity providers make sure you check out the Atlas documentation.

15. But what about programmatic access to Atlas? You have the option to use API keys or create Service Accounts for accessing the Atlas Administration API.

16. While API keys are the legacy method, Service Accounts offer significant advantages: they leverage industry-standard OAuth2.0, authenticate via short-lived access tokens, and allow you to regularly rotate the Service Account's client secret. Both approaches provide secure access, enabling you to automate various processes while maintaining robust security.

17. Next, let's turn our attention to the database user authentication methods available in Atlas. We have several options, each offering its own advantages and potential drawbacks.

18. These include SCRAM (Salted Challenge Response Authentication Mechanism), Federated Authentication, x.509 certificates. Let's explore these options in greater detail to help you make an informed decision on which best suits your needs.

19. SCRAM is a simple username and password setup. It's ideal for dev environments where you need to move quickly. SCRAM is not recommended for production applications, because this method is less secure than the others. Even if you're only using SCRAM in dev, it's still important to securely manage these credentials. We recommend using strong passwords and a secure secrets manager like hashicorps vault.

20. Next, let's explore identity federation. Much like the federated authentication for Atlas users, identity federation for database users involves integrating with your organization's existing identity provider.

21. To set up identity federation you'll need to go to the federation management console within Atlas and complete the following steps in order: Add and verify your domains Configure your identity provider with Atlas Connect your domains with your identity provider And Activate your identity provider You can find detailed guides for each identity provider in the Atlas documentation.

22. When it comes to identity federation in Atlas, it can be applied to both workforce and workload users, serving different purposes based on their roles and requirements. Let's take a closer look at what these terms mean.

23. Starting with workforce users, these are the human users who access and manage MongoDB Atlas through interfaces like the web UI or command-line tools. By using identity federation, these users can authenticate with the credentials handled by your organization's identity provider, such as Okta or Microsoft Entra ID.

24. On the other hand, we have workload users which refer to non-human users, often applications or services, that need to interact with MongoDB Atlas programmatically. Typically, this interaction involves API keys or service accounts, establishing trust and managing access rights efficiently.

25. Workload Identity Federation can be configured for identities from each cloud provider or any OAuth2.0 compliant authorization service. Azure users can use Azure Service Principals and Managed Identities to secure workload users. On Google Cloud, you can leverage Google Service Accounts. And for those working with AWS, use AWS IAM roles. These allow you to securely authenticate and authorize application access to your MongoDB Atlas deployments.

26. Workforce and workload identity federation is ideal for centrally managing user and workload access via your organization's identity provider. This means you can keep everything centralized, making it straightforward to handle all your organization's user access from one place.

27. Next up, database users can use x.509 certificates to authenticate themselves. By using x.509 certificates we can take advantage of mutual TLS. Mutual TLS builds upon the standard TLS handshake by requiring both the client and the server to authenticate each other's certificate. This mutual authentication ensures that both parties involved in a communication are trusted.

28. X.509 is ideal for authenticating applications that need to connect to your Clusters.

29. When generating x.509 certificates you'll need to get them signed by a Certificate authority. For this, you have the option to use your own certificate authority or one of the many trusted ones.

30. Lastly, we have Lightweight Directory Access Protocol or LDAP for short. LDAP is a protocol used for accessing and maintaining distributed directory information services over a network. As of MongoDB 8.0, LDAP is being deprecated. That being said, it will continue to be available and operate for the lifetime of MongoDB 8, giving organizations ample time to migrate off of it. For more information on migrating off of LDAP, you can check out the Atlas documentation.

31. As you can see, Atlas offers a variety of robust authentication solutions. Choosing the right one often depends on your organization's specific security requirements.

32. Before we move on, let's take a moment to quickly recap what we learned.

33. First, we learned that the control plane is responsible for managing your Atlas environment.

34. Second, the data plane is focused on accessing and interacting with the data stored within Atlas clusters.

35. Next, we learned that the Atlas user is responsible for the control plane while the database user is responsible for the data plane. Given this, Atlas users and database users are separate identity types with their own authentication methods.

36. Finally, we covered the many different authentication methods for both Atlas and database users.
