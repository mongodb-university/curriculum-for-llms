---
title: "Managing Failover and Backups"
lesson_number: 4
skill: data-resilience-self-managed
kind: video_script
word_count: 1294
date_updated: 2025-12-09
learning_objectives:
  - Understand how Ops Manager supports failover and high availability for disaster recovery.
  - Use Ops Manager to monitor health and identify potential issues proactively.
  - Set up automated backups and restore workflows leveraging Ops Manager tools.
  - Implement data tiering strategies for efficient backup storage management.
  - Use workload isolation techniques to prevent performance impacts from concurrent operational and analytics workloads.
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/data-resilience-self-managed
  lesson: https://learn.mongodb.com/learn/course/data-resilience-self-managed/data-resilience-self-managed/managing-failover-and-backups?page=1
---

1. Even the most carefully designed systems can experience disruptions, whether it's from hardware failures, human error, ransomware attacks, or natural disasters so you have to be prepared to restore your data when disaster strikes.

2. In this video, we'll learn how MongoDB Ops Manager helps you manage failovers in a self-managed deployment. We'll also briefly discuss monitoring and alerting. Next, we'll focus on how to create Automated Backups, as well as how to implement Workload Isolation for self-managed MongoDB deployments. Let's dive in.

3. Ops Manager enables you to deploy, monitor, back up, and scale MongoDB on your own infrastructure.

4. When preparing a disaster recovery strategy, businesses typically start with two critical metrics: your Recovery Point Objective, or RPO, and your Recovery Time Objective, or RTO.

5. Your RPO answers the question: How much data can we afford to lose? It defines the maximum acceptable amount of data loss measured in time—whether that's seconds, minutes, hours, or even days.

6. Your RTO answers: How quickly do we need to be back up and running? It defines the maximum acceptable downtime before your business is significantly impacted.

7. By clearly defining your RPO and RTO for each workload, you can select the right combination of MongoDB features to meet your needs.

8. Before a failover happens, Ops Manager can help us monitor our Replica Set Health, as well as Configuring Alerts to notify us of potential issues before they trigger failovers. We should also periodically Validate our Failover Mechanisms in testing environments to verify that elections complete successfully and applications handle Primary changes gracefully.

9. Effective monitoring prevents small issues from becoming major outages. Ops Manager provides centralized observability for self-managed deployments, tracking critical metrics that indicate system health.

10. To get an overview of the general health of your cluster or observe a failover, navigate to the Ops Manager dashboard and select the list view for our deployment. The list view displays the current status of each node in our replica set. Healthy nodes show a green indicator, while nodes experiencing issues appear yellow or red.

11. Beyond basic health status, Ops Manager's Metrics tab provides detailed performance data across a variety of areas. Check out our skills on Monitoring Performance tools for a detailed look at important metrics to monitor and best practices for setting up alerts.

12. Even with a robust monitoring and alerting strategy, we can't prevent every problem. The next critical layer of protection is a solid backup strategy.

13. Backups defend against catastrophic events like regional outages or accidental data deletion. Ops Manager's automated backup system captures point-in-time snapshots of our data, enabling recovery to specific moments.

14. To begin the configuration, navigate to Continuous Backup in the sidebar under the Database heading. From here, we'll locate the process we want to back up from the list and click Start in the Status column. A pane for the backups will pop up for us to review the storage engine. Once we click Start, the automated backups are now active.

15. Ops Manager automatically creates snapshots on a schedule. By default, base snapshots are taken every 6 hours and retained for 2 days, daily snapshots are kept for 7 days, weekly snapshots for 4 weeks, and monthly snapshots for 13 months. Adjusting your snapshot frequency allows you to tighten your RPO. For example, a 6-hour interval means a maximum potential data loss of 6 hours of writes. Administrators can adjust both frequency and retention periods through the Edit Snapshot Schedule option, balancing recovery flexibility with storage costs.

16. With these automated snapshots in place, the actual recovery process is straightforward.

17. When we need to restore data, we just navigate to the "Continuous Backup" page for our project. From the "Overview" tab, we can select our deployment, and then either click on the options button to choose View all snapshots, or we can click on the "Restore or Download" button that appears when we hover over the status column. This opens the snapshots window that displays available restore points including stored snapshots and point-in-time options.

18. Ops Manager offers multiple restore types: we can restore from an existing snapshot, a specific point in time (date and time), or an oplog timestamp. For point-in-time restores, Ops Manager creates a custom snapshot that includes all operations up to your selected time.

19. There are a few other important considerations before using Ops Manager to restore a cluster. When Ops Manager restores a cluster it removes all existing data from the target hosts and replaces it with backup data from our snapshot. For sharded clusters, we must restore all shards. Ops Manager will not restore a single shard only.

20. During an automated restore, select "Choose Cluster to Restore to" and specify the target project and cluster. Ops Manager displays the required storage space and replaces all existing data on the target cluster while preserving backup data and snapshots. Once everything looks ok, we just click the "Restore" button and then confirm our changes. Once that is done, a modal will appear letting us know our restore is in process. For large databases, restores may take several hours. Ops Manager allows you to monitor the progress of the restore via the modal and enables you to have a predictable timeline to communicate to stakeholders. Once complete, we can verify our data integrity by running sample queries against the restored deployment.

21. Beyond disaster recovery, another common operational challenge is managing different types of workloads on your MongoDB deployment. While backups protect against data loss, workload isolation protects your production performance from resource-intensive operations.

22. Workload isolation separates resource-intensive, non-critical operations, such as analytics queries, from your production traffic. MongoDB's read preference settings let us direct queries to specific replica set members. By configuring our analytics queries to read from Secondary nodes, we can preserve Primary node resources for production writes.

23. We can set this in our application code when we initiate the client as seen here. This directs all read operations through this client to Secondary nodes. Production write operations still go to the Primary, but your analytics workload no longer competes for Primary node resources.

24. For more advanced isolation, we can dedicate specific Secondary nodes to analytics workloads. In Ops Manager, we can navigate to our deployment and click "Modify" to adjust the member priorities. We'll set our analytics node priority to 0 and configure the member type to be hidden. This configuration ensures your resource-intensive analytics workloads remain completely isolated from your primary database operations. Once we click save, this node will exclusively serve analytics queries.

25. Other ways of isolating a workload include implementing one of MongoDB's multi-tenancy options. In more advanced replica set configurations, you could also use replica set tags to isolate certain types of workloads to specific members of a replica set or zone sharding to distribute data across specific shards based on predefined zone rules.

26. Fantastic! In this video, you learned how MongoDB's Ops manager helps you manage failovers and backups. We created automated backups and outlined the restoration process for our cluster. We also implemented Workload Isolation by leveraging read preference settings and priority adjustments to dedicate resources for analytics. We also explored how replica sets enable automatic failover and used Ops Manager to perform proactive monitoring of key metrics like replication lag and disk space.
