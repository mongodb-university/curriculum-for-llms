---
title: "Setting Alerts"
lesson_number: 7
skill: mongodb-monitoring-tooling
kind: video_script
word_count: 1039
date_updated: 2025-05-22
learning_objectives:
  - Configure alerts in Atlas
  - Identify key components of a good monitoring strategy
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/monitoring-tooling
  lesson: https://learn.mongodb.com/learn/course/monitoring-tooling/monitoring-tooling/setting-alerts
---

1. So you’ve identified some of the tools you can use to monitor mission critical metrics. But what should you do next? In this video, we will learn how to configure alerts in Atlas. We’ll also discuss implementing Operational Excellence into our monitoring strategy. Let's get started!

2. Alerts will let you know when certain metrics exceed specified thresholds. They’re a great way to keep track of events as they happen, and you can integrate alerts with tools like Slack, PagerDuty, and DataDog.

3. This integration ensures that critical notifications are incorporated into existing workflows, enabling teams to respond efficiently to issues.

4. Many metrics have default alert settings, but we can adjust default settings to fit our needs and add alerts that are not yet set.

5. Let’s now set alerts for our Operation counts, query targeting and average execution times.

6. If you haven’t already, or just need a refresher, check out our video on the Atlas Metrics panel to learn more about each of these metrics.

7. To configure alerts, we click on the Add Alert button from the Cluster Metrics page of our cluster. This takes us to our Project Alerts page. There are multiple categories of alerts that we can view or edit from this page. Let’s expand the host section to see more metrics. If an alert already exists, we simply click on the ellipses next to it and choose edit to make changes. But, in this case, we want to add new alerts.

8. Let's add an alert of our average execution times. To do so, we can click on the Add Alert button here. This opens a dialogue box for configuring our alert. The host category is already selected for us, but if we wanted to change to a different category, like execution, we could use the dropdown. The type lets us choose if we want to isolate this alert to only Primary or Secondary nodes, or other types of hosts. To define the alert condition, let’s simply select it from the "Condition Metric" dropdown menu. To save time scrolling through all of the available options, we can just delete the text in the box and begin typing “execution” to narrow the options down. From this list, let's select **"Average Execution Time reads is"** from the list.

9. In the next row, we can decide if we want to alert when values are above or below a threshold in the operator dropdown. We want to be alerted when we go over a value, so we will leave it as above. Next, we need to define the actual threshold. Keeping execution times below 50 milliseconds is ideal for us so we’ll enter 50 here and change the units from nanoseconds to milliseconds.

10. We want this alert to trigger if this happens on any of our hosts, but we could limit it to specific hosts by using the options available under the **"hosts where"** tab.

11. Finally, we need to add a notification method for the alert and define who will get notified. Alerts can either go to all users that have a role in this project, or we can choose specific roles. Since we are still a small company and want to make sure our alerts get as much visibility as possible, let's go with "All roles". We can configure notifications via email, SMS, or both. To prevent false alarms from temporary spikes, we'll trigger an alert only when the condition lasts for at least 5 minutes. This helps us focus on persistent problems, like escalating execution times. Once an alert is active, we'll receive notifications every 5 minutes.

12. Once we click save, the alert is configured and active.

13. Having alerts set up allows us to react to situations earlier, before they become problems, but to make our entire database ecosystem run smoother, we need to think about the concept of operational excellence. Our monitoring should be proactive and should be one component of a bigger plan to make things run smoothly and reliably. Some key ways to do this are sharing what we know, creating playbooks for overall system health, and making runbooks for when things go seriously wrong.

14. Knowledge sharing keeps everyone informed. Utilizing internal communication platforms and documentation systems helps teams stay updated on performance issues and changes. Internal knowledge bases help disseminate information on how systems operate. Additionally, participating in relevant communication channels enables open discussion about problems and solutions.

15. For alerts, having playbooks with step-by-step instructions is very helpful. This allows for consistent and effective responses to alerts, minimizing disruptions. These playbooks should integrate with our existing monitoring, communication, and incident management tools, ensuring automated alert notifications are sent to relevant team channels for quick communication and action.

16. When really critical stuff happens, runbooks give us a detailed guide to fix things fast. After these big events, we look back and learn, updating our runbooks so we're even more prepared next time.

17. Integrating these ideas into our daily work not only strengthens our technology, but also fosters a culture of continuous improvement, leading to greater efficiency and better decision-making.

18. By focusing on these key areas and how they connect to our monitoring and alerting, we create a clear story that links what we do with the bigger picture of running things efficiently and effectively.

19. Well done. In this video, we learned how to access the alert configuration in MongoDB Atlas and identify the crucial metrics of operation counts, query targeting, and average execution times for proactive monitoring. Then, we walked through the step-by-step process of adding a new alert for average execution time, including setting the threshold, duration, and notification preferences. Finally, we discussed tying it all together by fostering a culture of Operational excellence.
