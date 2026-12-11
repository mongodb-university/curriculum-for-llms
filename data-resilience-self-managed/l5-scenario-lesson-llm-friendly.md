---
title: "Data Resilience Scenario Lesson"
lesson_number: 5
skill: data-resilience-self-managed
kind: video_script
word_count: 1809
date_updated: 2025-12-17
learning_objectives:
  - Implement a multi-region replica set using Ops Manager.
  - Enable encryption at rest and TLS network encryption on a cluster.
  - Set user roles for a cluster.
  - Enable backup and perform a restore to a cluster using Ops Manager.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/data-resilience-self-managed
  lesson: https://learn.mongodb.com/learn/course/data-resilience-self-managed/data-resilience-self-managed/data-resilience-scenario?page=1
---

1. Let's bring everything we've learned about data resilience together and build a complete resilience strategy for a real-world scenario. While some of the steps will be abbreviated for the demonstration, this should give you a good picture of how to implement a data resilience strategy.

2. In this video, we'll design and implement a resilient MongoDB deployment for Leafy Bank, a fintech company specializing in online payment processing and investment services. Leafy Bank's primary mission is to safeguard customer data while maintaining uninterrupted service. As a financial company, they operate in a highly regulated environment and must implement data resiliency measures to comply with industry standards and ensure customer trust.

3. Understanding Leafy Bank's requirements is the first step to creating a strong data resilience strategy. Let's examine what they need.

4. Leafy Bank has two critical requirements that will drive our architectural decisions. First, they need the ability to remain fully operational in the event of a full cloud provider region outage. This ensures continuous service for customers even during major infrastructure failures. Second, all personally identifiable information must be encrypted so that only authorized users can see the data. This helps Leafy Bank comply with financial regulations, protect customer privacy, and maintain trust while mitigating the risk of data breaches.

5. Next, we know that Leafy Bank can tolerate losing no more than one minute of data and must restore operations within 15 minutes to minimize business disruption. This translates to a Recovery Point Objective or RPO of 1 minute and Recovery Time Objective or RTO of 15 minutes. Finally, backups must be retained for a total of 7 years. Warm data must be stored for two years while cold data must be stored for an additional five years. Access to this data must be restricted to privileged users, meaning no one can edit, modify, or delete backup copies without the proper permissions. These backups must be retained in multiple locations, including a long term archival located offsite for regulatory compliance and disaster recovery.

6. Let's start with the first requirement: remaining fully operational in the event of a full cloud provider region outage.

7. To remain operational during regional outages, we'll implement a Multi-Region data distribution replica set spanning multiple cloud provider regions.

8. For Leafy Bank, we'll deploy two members in US-East, two members in US-West, and one member in EU-Central. This distribution ensures we can survive a complete regional failure. Of course, multi-region resilience comes with trade-offs in complexity and latency that need to be carefully considered.

9. For this demonstration, we've already provisioned the necessary servers across our three regions. For information on how to do this, refer to the MongoDB Ops Manager documentation for detailed guidance on server provisioning and the MongoDB Agent installation process.

10. With our servers ready, let's create the cluster in Ops Manager. On our cluster creation page, let's name our cluster and shard prefix. We'll use LeafyBank for the cluster name and leafy shard for the prefix. We've set the version of MongoDB to 8.2.2 enterprise and have supplied the location for our data directories and log files on the nodes.

11. To add our nodes to the shard replica set, we just need to expand the shard settings and select the nodes from the dropdown. Since this is a sharded cluster, we'll also need to select the node for the mongos instance. For more information on sharded clusters and the roles each node plays, check out our skill on sharding.

12. With the configuration set, we can click the Create Cluster button.

13. Great! The sharded cluster is provisioned, but we have a warning that monitoring is not enabled. To fix this, we need to go to the Servers View in Ops Manager and enable monitoring at the server level. While we are doing this, we can also enable backups on the servers as well for use later.

14. That takes care of the first requirement. Now let's look at the second: encrypting all personally identifiable information, or PII. We'll focus on configuring TLS to keep the PII data encrypted in transit.

15. For TLS encryption, we'll need certificates for each server which we've already provisioned for this demonstration. Check out our Networking Security: Self-Managed skill for more information about how to set up TLS encryption in your self-managed deployment.

16. With the certificates on the nodes, we can go back to Ops Manager and click on Security. On the security page, we'll click here to edit the TLS settings for the cluster. Now, we can put the file path for our certificate under the TLS Certificate Authority File Path and TLS Cluster Certificate Authority File Path. After we click save, Ops Manager will configure the TLS settings across the cluster and we will see TLS Enabled on our cluster page.

17. This is great but when we're handling sensitive information like PII, we need an extra layer of protection.

18. To do this, we can use Client-Side Field Level Encryption or CSFLE with a remote Key Management System or KMS. With CSFLE, sensitive fields will be encrypted before they even leave leafy bank's application. This means your PII stays protected everywhere—while traveling over the network, in database memory, in storage and backups, and even in system logs. So, while CSFLE adds complexity through key management requirements, it will deliver end-to-end encryption protecting sensitive data.

19. To implement CSFLE, Leafy Bank can start by identifying which fields need protection—such as social security numbers or account information—then set up encryption keys using a key management service.

20. MongoDB provides client libraries for popular programming languages that make it easy to mark these sensitive fields for automatic encryption.

21. Nice work! Let's move onto the third requirement: achieving an RPO of 1 minute and an RTO of 15 minutes or less. We can achieve this by using Ops Manager to configure a continuous backup schedule for our cluster.

22. We'll start by navigating to the "Continuous Backup" section in Ops Manager and clicking on start next to our Leafy Bank deployment. We click "Start" again and Ops Manager will begin taking snapshots automatically. For our financial data, we'll customize the snapshot schedule to meet regulatory requirements. To do this, we'll "Edit Snapshot Schedule". We'll configure retention for our hourly snapshots to 5 days, daily snapshots to 15 days, weekly for 8 weeks, and monthly snapshots to 7 years to meet financial record-keeping regulations.

23. Perfect! Let's move onto our fourth requirement. We've already satisfied the first portion by setting our monthly snapshots to be retained for 7 years. Ops Manager allows us to back up the snapshots to a file system, blockstore, and an S3 bucket. Now, all we need to do is facilitate the offsite archive storage and restrict access to privileged users only.

24. For the offsite storage, we can download snapshots from Ops Manager and move them to our preferred archival location. When we are ready to do that, we can do so by navigating to the continuous backup page in Ops Manager, and selecting the View all Snapshots from the dropdown next to the backup we want to download. On the snapshots page, we can click on Restore or Download for the snapshot, and then on the sidebar, we click on the Download button. We then choose whether the restore link can be used once or infinitely and how long it is good for. Once we hit the Finalize request button, we can download our backup and move it to our archival location.

25. To avoid unnecessarily large databases, it's important to distinguish between moderately accessed, or 'warm', data and historical, or 'cold', data that is rarely, if ever, accessed. For Leafy Bank, warm data, such as transactions from the past 6 to 12 months, can be stored using several methods. One approach is to use secondary storage, like cost-effective HDDs. Cold data, including historical transactions older than 12 months, can be stored in external storage solutions such as AWS S3.

26. To tackle the last piece of the requirement we need to make sure that users can only interact with our cluster according to the principle of least privilege. So let's implement role-based access controls.

27. If we go to the MongoDB Users section on the Security page, we can add additional users by clicking here. That will open a dialogue to allow us to configure the users we need.

28. We want to create three specific users for our application. First, we need an admin user with root privileges to be able to handle any situation. This user will be the only user that can modify backups to satisfy the last portion of our backup requirements. Next, we need an application user for Leafy Bank's payment processing system. This user gets read and write access to the transactions database but nothing else. Finally, we need a reporting user for Leafy Bank's analytics team. This user gets read-only access to prevent accidental data modifications during analysis.

29. When we click on the Add new User button, we get a dialogue box like we see here. We'll need to add the user's name and the database that we are setting the permissions on. Then, we choose the roles from the dropdown and provide the password for the user's authentication. In this example, we are creating the paymentApp user and granting them read write permissions on the transactions database. To save this user, we just click the add user button. We can repeat this process for the other users as well. When finished, we can see that all three users are now listed on the MongoDB users security page with the correct permission in place.

30. Great Job so far! We've done a lot of work to configure MongoDB to meet all of Leafy Bank's requirements. With that completed, let's set up our monitoring alerts. Although not explicitly stated in the list of business requirements, this is a best practice and allows you to address issues early and avoid having to restore data in the first place.

31. From our cluster page, we can click on metrics, and then from the Cluster metrics page, we can click on the shard to get to the metrics page for the individual nodes in the shard. From here we can click on the add alert button to take us to the Project Alerts page. This page shows us all of the existing alerts and lets us add additional alerts.

32. For a financial services application, we'll configure several critical alerts including: replication lag, disk space percentage used, and we want to keep an eye on our connection count. To learn more about these metrics check out our documentation and Monitoring skill.

33. Excellent work! You've successfully designed and implemented a complete data resilience strategy for Leafy Bank. Let's review what we've accomplished.

34. We deployed a five-member geo-distributed replica set across US-East, US-West, and EU-Central, ensuring operations continue during regional failures. We enabled TLS encryption in transit to protect all PII. We configured automated backups with point-in-time recovery and customized retention policies to meet financial regulatory requirements. We implemented proactive monitoring with alerts for replication lag, disk space, and connection counts. We configured role-based access controls with separate users for administration, application access, and analytics.

35. This comprehensive approach ensures Leafy Bank can maintain customer trust, meet regulatory requirements, and provide uninterrupted service even when facing regional outages or security threats. You now have the practical experience to design and implement similar resilience strategies for your own deployments.
