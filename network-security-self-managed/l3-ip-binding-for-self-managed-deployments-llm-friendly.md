---
title: IP Binding for Self-Managed Deployments
lesson_number: 3
skill: network-security-self-managed
kind: video_script
word_count: 1063
date_updated: 2025-09-02
learning_objectives:
  - LWBAT add and remove entries to the IP Bindings List
  - LWBAT describe the purpose of the IP Binding List
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/networking-security-self-managed
  lesson: https://learn.mongodb.com/learn/course/networking-security-self-managed/networking-security-self-managed/ip-binding-for-self-managed-deployments
---

1. While connecting to your MongoDB deployment is necessary, it's equally important to control who can establish these connections. Setting up authentication and authorization provides a good security foundation, but effective security requires multiple layers of protection. One additional layer we can implement is restricting which IP addresses can access your MongoDB deployment.

2. In this lesson, we'll explore what IP binding is and how we can configure it in a MongoDB deployment. Let’s begin!

3. The public internet connects billions of devices worldwide, creating an interconnected network that allows information to flow freely. While this connectivity brings tremendous benefits, it also introduces security challenges.

4. Leaving your MongoDB deployment accessible to the entire public internet creates a significant security risk. Even with authentication enabled, your system still needs to process connection attempts from unauthorized sources, potentially exposing it to brute force attacks or yet-undiscovered vulnerabilities.

5. Each connection attempt to your database represents a potential entry point. Without proper controls, your data might be at risk of unauthorized access, modification, or even deletion. This is why limiting access to your MongoDB deployment  is so important.

6. For many organizations, data protection isn't just good practice—it's a legal requirement. Various regulations like GDPR, HIPAA, and others mandate specific security controls for different types of data. Controlling who can connect to your database is often a core requirement of these regulations.

7. By implementing IP binding, we can restrict which IP addresses can even attempt to communicate with your MongoDB instance. This works hand-in-hand with firewall rules to create multiple layers of protection.

8. IP binding acts as a first layer of defense by restricting access to specific IP addresses. On the other hand, firewalls act as a broader security mechanism at the network level, protecting against unauthorized access and traffic across the entire network infrastructure. For example, you can configure your firewall to restrict MongoDB traffic to only accept connections from whitelisted client IP addresses.

9. Firewall configuration is both a science and an art - we'll explore more advanced configurations and best practices in the next video.

10. In this video, we'll focus specifically on configuring IP binding within your mongod configuration file. Let’s get started.

11. Within the \`net\` section of the \`mongod\` configuration file, the \`port\` and \`bindIp\` fields define the IP address and port where MongoDB listens for incoming connections.

12. By default, MongoDB only listens on port 27017 and IP address  \`127.0.0.1\`, meaning it only accepts connections from the same machine where it's running. This default prevents all remote access. Let’s change that.

13. MongoDB's IP binding system supports both IPv4 and IPv6 addresses, giving you flexibility in how you define your network architecture. You can specify addresses in several formats: - IPv4 addresses - IPv6 addresses  - DNS hostnames that resolve to IPv4 or IPv6 addresses - Or Unix domain socket paths for local connections

14. When configuring production systems, we recommend using DNS hostnames rather than hard-coded IP addresses. This provides more flexibility since IP addresses can change, while your hostname can remain consistent. Using hostnames is especially important for replica sets and sharded clusters, where MongoDB nodes need reliable ways to find each other.

15. If you need to specify multiple addresses you can do so by separating them with commas. For example, this configuration would allow connections from the local machine, the specific IP address 192.168.1.10, and whatever IP address the hostname mongodb.example.com resolves to.

16. If you need to allow connections from any IP address you can use \`0.0.0.0\` for all IPv4 addresses. Or you can use the bindIpAll setting instead. However, this approach is generally not recommended for production environments. Opening your database to all incoming connections significantly increases your security risk, especially if exposed to the public internet.

17. Keep in mind that when you use \`bindIpAll\`, it's mutually exclusive with \`bindIp\` - you can use one or the other, but not both in the same configuration.

18. Another secure approach for remote MongoDB access is using a Virtual Private Network (VPN). A VPN establishes an encrypted connection over the internet between your device and a remote server, creating a secure tunnel that prevents your data and online activity from being exposed to public networks.

19. When using a VPN, devices receive private IP addresses that aren't routable on the public internet. With this setup, you can configure your MongoDB instance to listen on its private VPN address. This configuration allows MongoDB to accept connections from the local machine and from any device that has VPN access to the specified private IP address.

20. The primary benefit is security through isolation - your MongoDB deployment remains completely hidden from the public internet while still allowing remote connections through the VPN's secure channel. For this to work effectively, both your MongoDB server and any connecting clients must be properly configured within the same VPN network.

21. Once you've updated your MongoDB configuration file with the appropriate IP binding settings, you'll need to restart your MongoDB instance for the changes to take effect.

22. Keep in mind if your deployment is using a replica set you can perform a rolling restart to avoid downtime. Restart one node at a time, starting with secondary nodes, and verify each node rejoins the set before moving to the next.

23. Once complete, it's good practice to test connectivity from both allowed and restricted IP addresses to confirm your binding settings are working as expected. Connections from unauthorized IP addresses should be rejected with a connection error.

24. Remember that IP binding is just one layer of your security strategy. While it restricts which machines can connect to your MongoDB instance, it doesn't authenticate users or encrypt data in transit. Consider combining IP binding with: - User authentication and authorization - TLS/SSL encryption for data in transit - And firewall rules as an additional network-layer protection

25. Great work! Let’s take a moment to recap what we learned in this lesson.

26. First, we learned that the public internet connects billions of devices worldwide, creating an interconnected network that allows information to flow freely.  We also learned that having a mongodb instance open to all connections on the public web leaves us vulnerable to unauthorized access to our data.

27. After that we learned that IP binding allows us to control where machines are connecting to our mongodb instance from. Once we learned about ip binding, we explored how we can configure it for ourselves

28. Finally, we applied our new settings by performing a rolling restart on our mongodb deployment.
