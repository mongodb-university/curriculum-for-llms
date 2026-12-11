---
title: Networking Security
lesson_number: 1
skill: network-security-self-managed
kind: video_script
word_count: 1161
date_updated: 2025-10-28
learning_objectives:
  - Define Transport Layer Security (TLS)
  - Explain the purpose of TLS in network encryption
  - Identify that TLS enabled by default in Atlas
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/networking-security-self-managed
  lesson: https://learn.mongodb.com/learn/course/networking-security-self-managed/networking-security-self-managed/networking-security
---

1. Imagine an application running on a server or cloud provider. When the application connects to a database, data doesn't simply teleport from one place to another—it travels across the internet through multiple routers and networks.

2. When your application needs to read or write data to MongoDB, it transmits packets of information that must reach database servers securely. This journey can occur either through public internet infrastructure or private networks.

3. This setup results in several security concerns. For example, the data might be visible to others while in transit through the public web. Without proper protections, malicious actors might try to intercept or manipulate the data as it moves across networks. Even when using private networks, a zero trust security-model applies, meaning no connection is inherently trusted based solely on its network origin.

4. A widely adopted strategy to prevent this vulnerability is Transport Layer Security or TLS. In this video, we’ll discuss TLS, and its importance in secure communications. Next, we'll explore the different types of certificates involved in implementing TLS and examine how they work together to ensure secure communication. Finally, we'll discuss how to use TLS within MongoDB. Let’s get started!

5. TLS is a cryptographic protocol that ensures communication over the network is secure. Oftentimes you'll hear the term SSL or the Secured Sockets Layer, mentioned along with TLS. This is because TLS is an evolution of the legacy SSL protocol.

6. It's likely that you've heard of TLS before since it’s widely used across the internet. For example, HTTPS, which appears in front of web addresses, signifies that the website you're visiting is using TLS to secure its web traffic.

7. So, how does TLS work? TLS protects your online communications through several parts working together in a step-by-step process.

8. When you connect to a secure website, your device and the website's server start with a "handshake" to set up security. First, the server shows its digital certificate - basically an ID card that contains the server's public key (one half of a key pair) and proves who they are. This certificate comes from a Certificate Authority or CA, which is like a trusted official who verifies identities online. Your device checks if this certificate is real by making sure it was signed by a trusted CA. This prevents you from connecting to fake websites.

9. The key pairs used in TLS have two parts: a public key that can be shared, and a private key that stays secret. These keys work together - what one locks, only the other can unlock. This system helps your device and the server create temporary "session keys" that will encrypt your actual conversation. Both sides also agree on which security methods (called a cipher suite) they'll use to protect your data. Think of this as choosing which locks and alarms to use on your house. After setting everything up, all messages travel encrypted with the session keys. This means anyone listening in would only see scrambled data. To make sure messages aren't changed during delivery, TLS uses Message Authentication Codes or MACs - like tamper-evident seals that break if someone messes with your data. If the MAC doesn't match when a message arrives, your device knows something went wrong.

10. This whole system keeps your information private, confirms who you're talking to, and ensures your messages arrive exactly as sent.

11. As you can see, TLS does quite a bit to keep our data safe! And, we can use TLS to enhance MongoDB's security by encrypting client-server communication, securing replica sets and sharded clusters, and protecting sensitive data during transmission.

12. For example, let’s say we want to enable TLS to secure the internal  communications between the nodes in a 3-member replica set.

13. The first step in securing communication is to verify the identity of the peers. To do this, we use a digital certificate for each member of the replica set. In our example the Certificates are emitted by a Certificate Authority or CA we trust. Because anyone can create their own certificates, a certificate must be signed by a trusted CA to be considered authentic. The CA verifies the identity of the certificate owner and ensures its legitimacy. This process establishes trust between the communicating parties.

14. Next, to initiate a secure connection and encrypt messages, each node needs a pair of keys: a public key and a private key.

15. The public key is part of a node's digital certificate, serving as the node's digital identity. It is used during the key exchange process to establish a secure session. Data encrypted with the public key can only be decrypted using the corresponding private key, which remains confidential to the node.

16. The node's private key, on the other hand, is used to decrypt data that was encrypted with the node's corresponding public key. The private key can also be used to create digital signatures, which verify the node's identity, ensure the integrity of the message, and confirm that communication is with the intended node.

17. In summary, the public key is used for encrypting initial connection data and verifying digital signatures, and it is publicly available.

18. The private key is used for decrypting initial connection data and creating digital signatures, and it is kept confidential. Together, they enable secure, authenticated, and encrypted communication over the network.

19. With a trusted digital certificate issued by a trusted certificate authority and cryptographic keys, our replica set members can securely connect to each other using the certificates, encrypt all communication between members, and ensure that data integrity is maintained, preventing unauthorized access or tampering during replication.

20. This is just a high level overview of how TLS works. If you're setting up TLS on your own system, make sure to follow best practices when creating and managing certificates. Some of these include: Regularly rotating certificates, Revoking invalid certificates,  And automating  certificate management. These are just a few of the best practices but I encourage you to read more on them.

21. Setting up network encryption might seem complex, but Atlas simplifies this process by enabling and configuring network encryption by default—a feature that cannot be disabled.

22. However, we also provide the flexibility to customize your cluster's security further by allowing you to select stronger ciphers when configuring your Atlas cluster.

23. Awesome work. We covered a lot in this lesson so let’s take a moment to recap.

24. First, we learned that Transport Layer Security or TLS is a cryptographic protocol that helps ensure  secure communication over the network.

25. After that, we learned that in order to use TLS we need to have a trusted certificate authority that will issue signed certificates that can be verified.

26. Next, we learned that each replica set member needs a pair of cryptographic keys: a public and a private key. The public key is used for encryption and signature verification and is widely distributed. The private key is used for decryption and creating digital signatures and it's kept confidential.

27. Finally, we took a brief look at some of the best practices for creating and managing certificates.
