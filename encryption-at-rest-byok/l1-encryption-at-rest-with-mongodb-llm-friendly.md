---
title: "Encryption at Rest with MongoDB"
lesson_number: 1
skill: encryption-at-rest-byok
kind: video_script
word_count: 907
date_updated: 2025-09-09
learning_objectives:
  - Identify the encryption at rest options available in MongoDB
  - Define encryption at rest
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/encryption-at-rest
  lesson: https://learn.mongodb.com/learn/course/encryption-at-rest/encryption-at-rest/encryption-at-rest-with-mongodb?page=1
---

1. How do you protect sensitive data even when your storage devices fall into the wrong hands? This question has plagued database administrators and security experts alike. Encryption at Rest mitigates these threats. Let's dive in and see how it all works!

2. In this video, we'll explore what encryption at rest is, the benefits it brings to data protection, and how MongoDB implements it.

3. Before we dive in, let's take a moment to define what encryption at rest is. First, what do we mean by 'at rest'? Data at rest refers to data that has been written to a storage disk.

4. Encryption at rest is the act of protecting all data that has been written to disk from unauthorized access. Both Atlas and MongoDB Enterprise Advanced support this type of encryption.

5. But why do we need to encrypt the data on disk if we have other security practices in place?

6. Good question. Encryption at rest is one of our best defenses against data breaches and/or unauthorized access to our data. Without the right keys, the people who gained access to our data will not be able to read the data.

7. Encryption at rest also provides the added benefits of maintaining data confidentiality, ensuring compliance with key regulatory standards, and offering the peace of mind that your sensitive information is securely protected. Not only that, but it signifies to your users that you are committed to keeping their data protected - fostering trust between you and your users.

8. Let's talk about some of the most common strategies for encryption at rest:

11. Full Volume or Full Disk Encryption protects the entire storage disk on the database server, safeguarding against physical security threats. However, it's important to note that when the volume is mounted and running, privileged users with access to the server may be able to access the database files.

12. Database-Level Encryption: secures all data within the database environment itself, using the database management system's built-in capabilities for enhanced security. This level of encryption is effective against privileged users with access to the servers.

13. Implementing multiple types of encryption can increase system complexity and require a variety of tools. Careful consideration is essential to avoid operational intricacies. Now let's shift our attention to how encryption at rest works in MongoDB.

14. MongoDB has native support for encryption at-rest directly through its WiredTiger storage engine. This feature allows it to encrypt data files such that only parties with the decryption key can read data.

15. To securely encrypt your data on disk, MongoDB uses both a Master Key and a Data Encryption Key which is often abbreviated to DEK. The master key is used to encrypt and decrypt the data encryption keys. The master key is stored separately from your database and data encryption keys, using a Key Management Service that communicates through the Key Management Interoperability Protocol.

16. A Key Management Service or KMS is like a secure digital vault that creates, stores, and manages the cryptographic keys.

17. The Key Management Interoperability Protocol or KMIP is an open standard that allows a KMS to communicate securely with various systems and applications for cryptographic operations. This standardized protocol simplifies and unifies the management of encryption keys throughout their entire lifecycle.

18. By using a KMIP compliant KMS, organizations can use different software vendors and platforms while maintaining consistent, secure key management practices across their entire infrastructure.

19. The Data Encryption Key or DEK, on the other hand, is stored locally on the MongoDB server and is encrypted using the master key. DEKs are used to encrypt and decrypt the data on the storage disk. Even if someone gains unauthorized access to our data, they still cannot decrypt it without the master key.

20. Now that you understand how encryption at rest is used with MongoDB, let's quickly discuss the differences between Atlas and self-managed deployments.

21. Atlas uses full disk encryption by default. As an additional security layer you can enable storage engine level encryption by bringing your own keys. If you decide to leave and take your key with you, no one will be able to read the data unless the master key is returned.

22. For MongoDB Enterprise Advanced deployments, MongoDB creates and manages the Data Encryption Keys while you'll need to generate and maintain the master key.

23. As you can see, encryption at rest is an essential tool to protect your data from breaches and unauthorized access.

24. Let's take a moment to recap what we learned in this video:

25. First, we learned that encryption at rest is the process of encrypting data that has been written to the storage disk.

26. We also learned that both MongoDB Atlas and Enterprise Advanced support encryption at rest.

27. Finally, we explored how MongoDB uses a master key and data encryption keys to encrypt the data stored on disk.
