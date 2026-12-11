---
title: "Security and Compliance"
lesson_number: 3
skill: data-resilience-self-managed
kind: video_script
word_count: 1025
date_updated: 2025-12-10
learning_objectives:
  - Understand how MongoDB can support data sovereignty through geo-distributed clusters.
  - Explore security best practices for protecting sensitive information and ensuring compliance across deployments.
  - Learn how to use access controls to enforce secure handling of data within self-managed systems.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/data-resilience-self-managed
  lesson: https://learn.mongodb.com/learn/course/data-resilience-self-managed/data-resilience-self-managed/security-and-compliance?page=1
---

1. We've all heard the phrase "Data is the new currency." Your data is your most valuable asset, but are you protecting it and meeting your legal obligations?

2. Security and compliance are foundational pillars of data resilience. While high availability ensures your systems stay operational, security protects sensitive data from unauthorized access, and compliance ensures you meet regulatory requirements like GDPR, HIPAA, and SOC2. Failing to address these concerns can result in legal penalties, revenue losses, and damaged customer trust.

3. In this video, we'll explore how to secure your self-managed MongoDB deployments while meeting regulatory compliance requirements. We'll explore how MongoDB achieves data sovereignty through geo-distributed clusters, security best practices, and access control strategies. Let's dive in.

4. Data sovereignty requires that certain types of data must reside in specific geographic locations. For example, GDPR mandates that personally identifiable information about European citizens must be stored within the European Union. Similarly, HIPAA has requirements for where healthcare data can be stored in the United States.

5. MongoDB enables data sovereignty through its sharded cluster architecture combined with zone-based sharding. This approach allows you to place specific data in designated geographic regions while maintaining a unified database system.

6. Zone-based sharding allows you to control which shards store specific ranges of data. By tagging shards with zone names and defining ranges, MongoDB routes documents to appropriate geographic locations.

7. To do so, we'd first deploy a sharded cluster with shards distributed across both regions. In our EU data center, we might deploy two shards tagged as "EU." In our US data center, we'd deploy two additional shards tagged as "US." Next, we'd configure zone ranges for our customer collection. For customers with addresses in EU countries, we'd create a zone range that maps to the "EU" tag. For customers in North America, we'd map their data to the "US" tag.

8. Here's what the configuration would look like in the MongoDB shell. To configure the shards in each zone, we use the addShardToZone command. Then, we specify the range of shard keys we want to go to that zone with the updateZoneKeyRange command. Since we want all documents in this zone, we use MinKey and MaxKey as the values for our id field. Finally, we shard the collection via the shardCollection command on the id field using hashed sharding. With this configuration, MongoDB automatically routes European customer data to EU shards and North American data to US shards, satisfying regulatory requirements while maintaining query performance across your global system.

9. While zone-based sharding allows you to store data according to residency requirements, a complete compliance strategy must also protect data against threats. Once your topology is established, you must turn your attention to hardening the cluster itself. A cluster that stays online during a regional failure is only truly resilient if its security remains intact. An available but unencrypted database is a liability, not a success.

10. Implementing robust security measures protects sensitive data and ensures compliance with regulatory standards. MongoDB provides several security capabilities that you should prioritize in your self-managed deployments. These capabilities include isolation, encryption, and access controls. Let's look at each in more detail.

11. Workload Isolation Using Dedicated Clusters is your first line of defense. For sensitive data subject to strict regulations, create separate MongoDB clusters isolated from other workloads. For example, if you're storing medical records that must comply with HIPAA, deploy a dedicated cluster on separate nodes. This isolation prevents accidental data exposure and simplifies compliance audits.

12. Next, Encryption protects our data both in transit and at rest. MongoDB supports SSL/TLS encryption for connections between clients and servers, preventing interception of data as it moves across networks. To enable encrypted connections, you'll need to configure your MongoDB instances with TLS certificates.

13. Here's an example of starting a mongod instance with TLS enabled: We pass the --tlsMode flag with the requireTLS argument. This makes the server use and accept only TLS encrypted connections. Then, we pass the --tlsCertificateKeyFile flag and provide the path to the .pem file that contains both the TLS certificate and key. Finally, we pass the --tlsCAFile flag and provide the path to the .pem file that contains the root certificate chain from the Certificate Authority.

14. SSL and TLS provide encryption for network traffic, but we want to also encrypt the data as it resides on our server. This is where encryption at rest is valuable.

15. For encryption at rest, MongoDB Enterprise supports native encryption, which we can configure during the mongod startup as seen here. We also have the option to configure operating system-level disk encryption. Check out our skills on Networking Security and Encryption at Rest to learn more!

16. Access Controls with Role-Based Authentication restrict who can access your data and what operations they can perform. MongoDB's Role-Based Access Control allows you to create users with varying permission levels. In the example seen here, we've created three different users with varying levels of permission. Our first user, named reportingUser, only has read access. The dbAdmin user can manage database configurations but cannot read actual customer data. And finally, our superAdmin is a superuser with full permissions for emergency situations.

17. Check out our skills on Authentication and Authorization to learn more!

18. The final piece of our security work involves Infrastructure Security. To harden our system, we should disable unnecessary ports, configure firewall rules to restrict access to MongoDB ports (typically 27017), and regularly audit software dependencies for vulnerabilities. We should also have runbooks to ensure our operating system and MongoDB versions receive timely security patches.

19. Notably, tools like Ops Manager and Cloud Manager provide centralized access control management across distributed deployments and generate security compliance reports for audits, simplifying the administrative burden of maintaining secure systems.

20. Runbooks should also require that we regularly test our failover processes to validate that recovery happens seamlessly during disruptions. There should be scheduled, periodic failover drills where we intentionally shut down primary nodes and verify that our applications automatically reconnect to newly elected primaries without data loss.

21. Well done! In this video, you learned how MongoDB supports data sovereignty through geographically distributed clusters, and explored security best practices including isolation, encryption, and role-based access controls. By implementing these security and compliance measures in your self-managed MongoDB deployments, you'll protect sensitive data, meet regulatory requirements, and maintain customer trust as your systems scale.
