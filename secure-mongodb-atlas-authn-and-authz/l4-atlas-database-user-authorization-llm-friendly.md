---
title: Database User Authorization
lesson_number: 4
skill: secure-mongodb-atlas-authn-and-authz
kind: video_script
word_count: 1377
date_updated: 2025-03-06
learning_objectives:
  - Understand roles and privileges for db users
  - Create a custom role for a database user
  - Assign a specific role to a database user
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/secure-mongodb-atlas-authn-and-authz
  lesson: https://learn.mongodb.com/learn/course/secure-mongodb-atlas-authn-and-authz/secure-mongodb-atlas-authn-and-authz/manage-database-user-roles-and-privileges
---

1. How do you ensure that each visitor only accesses the materials they're allowed to see? That's where database user authorization comes in. It's the essential mechanism that controls who gets to view or modify data within your database, safeguarding against unauthorized access and protecting your data. In this video, we'll focus on the data plane. We'll discuss database users and the roles they use to connect to a MongoDB cluster.

2. We'll cover three topics: Understanding built-in roles and privileges available for database users. Creating a custom role; and Assigning that role to a new database user.

3. Before we begin, let's take a moment to recap what a database user is. Database users interact directly with databases. In MongoDB, a database user serves as a credential for authenticating to your cluster, acting as a unique entity with specific permissions that determine actions you can perform within the database.

4. In MongoDB, roles are essentially collections of privileges that grant users the ability to perform specific operations within the database. And, privileges, define the actions a role permits, such as reading or writing data.

5. Database users have the flexibility to choose between built-in roles, custom roles, or even a combination of both to suit your needs.

6. Let's dive in and explore both options, starting with the built-in roles of atlasAdmin, readWriteAnyDatabase, and readAnyDatabase to get a better sense of their responsibilities.

7. The atlasAdmin role includes privileges like performing administrative tasks across all databases within the cluster, managing shards, and configuring database settings.

8. The readWriteAnyDatabase role, as its name suggests, allows users to perform read and write operations on any database within the cluster.

9. Lastly, the readAnyDatabase role permits users to read data from all databases but doesn't allow any modifications.

10. Due to the significant level of access these roles provide, it's important to use them sparingly and only when absolutely necessary, to adhere to security best practices. Consider the principle of least privilege, giving users only the access necessary to perform their responsibilities.

11. But what if you need more fine-grained control over what a database user can access and do?

12. MongoDB's flexibility allows us to define precise privileges. A custom role, specifies the actions allowed for a role across multiple collections or databases, ensuring users have only the permissions they need.

13. Let's create our own custom role that can read one collection and insert into another collection.

14. For this, we'll use the Atlas Admin API which requires you to generate API keys prior to using it. You also have the option to use the UI or CLI for this task. First, let's set our header information. We'll specify the API version to ensure the response is compatible with our expectations—details can be found in the Atlas Admin API documentation. Additionally, we'll indicate the format of the data we're sending. After that, we'll send a POST request to the custom db roles endpoint providing the groupId for the Atlas project.. Next, we send along the data that contains the custom db role's configuration.

15. Let's go over these fields at a high level, before we get into the contents of each. The data we send along includes the actions this role will be able to perform. Actions translate to the specific privileges we want this role to have. Next, we have the option to define whether this role inherits privileges from existing roles. Inherited roles allow the new role to automatically include all the privileges of the specified roles. This streamlines permissions management by building on already established sets of privileges. Finally, we provide the name we want for the custom role. It's always a good idea to use descriptive names. Now, let's dive into the actions and inherited roles to get a better sense of how they work.

16. Let's start with the actions field which expects an array that includes the action we want this role to have. Here, we're specifying two actions: FIND and INSERT. We then define the resources these actions can be performed on. For the FIND action we specify the sales collection in the catalog database. For the INSERT action we specify the return collection in the same database. You may have noticed the 'cluster' field. If this is set to true, the collection and db fields are ignored so the action is enabled for the entire cluster. We don't want to allow that for this custom role so we set it to false and define the specific databases and collections for each action.

17. Lastly, we have the inherited roles field. Here, if we want our custom role to inherit existing permissions, we supply a list of existing roles and the databases they should apply to for the custom role . We'll skip this for now since we don't want our custom role to inherit any other privileges.

18. With that complete, we can send our request which will create the custom database user role. Now, let's create a new database user that uses the custom role we just created.

19. Just like earlier, we must provide our api key along with the required headers. Next, we specify a POST request to the database users endpoint, along with our group ID. We also send the data that contains the configuration of our new database user.

20. The configuration for the new user must contain the database this user will authenticate on, the group ID, and since we'll be authenticating with SCRAM we need to provide a password. Depending on the Authentication method you choose, the kind of information will vary. For your desired authentication method, check out the Atlas Admin API Documentation.

21. After that, we provide roles for our user. Then, we specify the database that our custom role is scoped to. In Atlas, all roles are scoped to the admin database but this doesn't mean the role has access to the admin database. Next, we provide the name of the role and in our case, we're using the custom database role we created.

22. Next, we define the scope of the user. By specifying which cluster the user has access to and the type. Type refers to either the Cluster, Data Lake, or Stream for stream processing. If left blank, the user will have access to all three. Since our user is limited to a few actions, we'll set the type to Cluster.

23. Finally, we provide the username that we want this database user to have.

24. If successful, we will receive a response 201 confirming the creation of the database user. Followed by the response code, we also receive a document with the users information.

25. Now, we can send this request and the database user will be created with the custom database role.

26. To test it, let's authenticate to our cluster with the new database user. Remember, we assigned a custom role to our database user, granting them read access to the sales collection and permission to insert items into the return collection. Keep in mind, if you are using a different authentication method, this may look a little different.

27. Once we have successfully connected, switch to the catalog database. Let's try inserting a test document into the sales collection to see what happens.

28. When we run the command, we receive an error. It's not often that getting an error is a good sign, but in this case it is. The error is telling us that our database user is not authorized to perform an insert operation on the sales collection.

29. This is exactly what we wanted to happen since this user is only allowed to read from the sales and to insert into the returns collections. This was just a small sample of the different roles and privileges available for database users. For a full list, make sure you check out the Atlas documentation.

30. Awesome work. We have given a database user the authorization to access specific resources in our Atlas Cluster. Let's take a moment to recap what we've learned.

31. We began by discussing the roles and privileges available to database users, highlighting the built-in roles.

32. Next we created a custom role that grants specific privileges tailored to our needs for more precise access control.

33. Lastly, we walked through a code example demonstrating how to establish a custom role and create a new database user assigned to that role.
