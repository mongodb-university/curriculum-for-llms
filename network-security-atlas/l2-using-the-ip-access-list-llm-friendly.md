---
title: Using the IP Access List
lesson_number: 2
skill: network-security-atlas
kind: video_script
word_count: 1364
date_updated: 2025-09-02
learning_objectives:
  - LWBAT add and remove entries to the IP Access List
  - LWBAT describe the purpose of the IP Access List
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/networking-security-atlas
  lesson: https://learn.mongodb.com/learn/course/networking-security-atlas/networking-security-atlas/using-the-ip-access-list
---

1. When you build something valuable, you want to control who can access it. Your MongoDB Atlas database contains your organization's important data, and deciding who can connect to it is a fundamental part of good database management.

2. The IP access list in MongoDB Atlas gives you precise control over which computers or networks can communicate with your cluster. It's like having a guest list for your database - only those with approved IP addresses get to interact with your data.

3. In this video, we'll explore how to use MongoDB Atlas's IP access list feature to manage access to your cluster. We’ll learn how to add trusted addresses, review your current settings, and modify the list as your needs change.  Let’s begin!

4. The public internet connects billions of devices worldwide, creating an interconnected network that allows information to flow freely. While this connectivity brings tremendous benefits, it also introduces security challenges.

5. Without proper network security hardening, systems exposed to public internet like databases can be potentially accessed by anyone with access to the internet.This includes legitimate users but also potential attackers who constantly scan for systems with security weaknesses.

6. Each connection attempt to your database represents a potential entry point. Without proper controls, your data might be at risk of unauthorized access, modification, or even deletion. This is why limiting access to your MongoDB Atlas cluster is so important.

7. For many organizations, data protection isn't just good practice—it's a legal requirement. Various regulations like GDPR, HIPAA, and others mandate specific security controls for different types of data. Controlling who can connect to your database is often a core requirement of these regulations.

8. The IP access list in MongoDB Atlas serves as a gatekeeper for your database. It allows you to specify which IP addresses or IP ranges can connect to your Atlas clusters. However, it's important to recognize that IP access lists are a relatively basic security measure with limitations. They can be circumvented through techniques like IP spoofing, where attackers disguise their true IP address to appear as a trusted source. IP access lists should be implemented as just one component of a comprehensive security strategy.

9. Here's how it works: Atlas checks the source IP address of every connection attempt against your access list. If the IP address is on the list, the connection can proceed to authentication. If not, the connection is rejected immediately—no questions asked.

10. By default, MongoDB Atlas takes a security-first approach. When you first create a cluster,only Atlas-managed IP addresses (other cluster nodes and the Atlas control plane) are allowed to connect, while all other external IP addresses are blocked. This means your database starts in a completely locked-down state, and you must explicitly add the IP addresses that need access.

11. Each MongoDB Atlas project can have up to 200 IP addresses or CIDR ranges in its access list. While this provides plenty of flexibility, it's good practice to keep this list as small as possible. The fewer IP addresses allowed to connect, the smaller your potential attack surface. For temporary access needs—such as when a developer needs brief access to troubleshoot an issue—Atlas offers temporary IP entries. These automatically expire after a set period, reducing the risk of forgotten access permissions.

12. Regular auditing of your IP access list is an important maintenance task. Over time, as systems change or projects end, some IP addresses may no longer need access. Removing these unused entries helps maintain a clean, secure environment. Remember that the IP access list works alongside your authentication and authorization systems. It doesn't replace the need for strong passwords and proper user roles, but rather complements them by adding an additional security layer.

13. Now that we understand the concept and importance of the IP access list, let's add an IP address to our MongoDB Atlas project. We'll use the Atlas Command Line Interface (CLI) for this task, though you could also do this through the Atlas web dashboard or the Admin API. The Atlas CLI makes it straightforward to manage your access list. To add a new IP address, we use the \`accessList create\` command.

14. We start off by specifying the ip address that you want added to the access list. If you want to add your current IP address without having to look it up, the Atlas CLI offers a helpful shortcut with the \`--currentIp\` option. This automatically detects and adds the IP address you're connecting from. When you want  to grant temporary access, use the \`--deleteAfter\` option. This creates an entry that will automatically be removed after a specified time period. Dates and times should adhere to the ISO-8601 UTC format. Next, we specify the id of the project we want this ip address to be added to. Finally, the \`--comment\` parameter helps you remember why this IP was added, which becomes valuable when reviewing your access list later.

15. After adding an IP address, applications and tools connecting from that address will be able to attempt authentication with your cluster. This two-step security process—first checking the IP and then verifying credentials—provides an effective security boundary. Once you've added IP addresses to your access list, you'll need to monitor and manage them. The Atlas CLI provides several helpful commands for this purpose.

16. To view the IP access list, use the \`accessLists list\` command. For this command we have to specify the project that we want to view the IP Access List for.  We also have the option to choose the output format. Here, we’ll specify JSON for the format.

17. When we run this command, we see a complete list of all entries in the access list. Each entry shows the IP address or range, when it was added, and any comments.

18. For a more detailed view of a specific entry, you can use the \`accessLists describe\` command. For this command we have to provide the ip address we want to inspect along with the project id. Like before, we can also specify the output format.

19. This single-entry view offers the same details as before, including current status and metadata. The detailed view is useful for confirming entry specifics, such as whether it's temporary and its expiration date.

20. To delete an IP address from your access list, use the \`accessLists delete\` command. Similar to before, we specify the ip address and the project id for the entry we want to remove.

21. After running this command, you will be prompted to confirm that you want to delete the specific IP address. Once confirmed, that IP address will no longer be able to connect to your clusters.

22. If you want further confirmation, you can verify the deletion was successful by running the list command again.

23. Now you'll see that the IP address you deleted is no longer in the results. This confirms that connections from that address will be rejected by Atlas.

24. Regular maintenance of your access list is a key security practice that helps ensure only currently authorized systems can connect to your database.

25. Great job! You've now learned how to use MongoDB Atlas's IP access list to control which IP addresses can connect to your clusters. Let's review what we covered:

26. We started by exploring why controlling access to your database is important in the context of the public internet. We saw that IP access lists act as a first line of defense, preventing unauthorized connection attempts.

27. Next, we learned that Atlas blocks all connections by default, requiring you to explicitly allow specific IP addresses or ranges. This security-first approach helps ensure your database is accessible only to authorized systems.

28. We then walked through adding an IP address using the Atlas CLI, including how to add your current IP and create temporary access entries. This flexibility allows you to manage access precisely according to your needs.

29. Finally, we explored how to view and manage your IP access list, including removing entries that are no longer needed. Regular maintenance of your access list is an essential security practice.

30. Remember that the IP access list works hand-in-hand with authentication and authorization. Together, these create multiple layers of security for your MongoDB Atlas clusters. By implementing these practices, you've taken an important step toward creating a secure database environment that protects your valuable data while still allowing legitimate access from your applications and tools.
