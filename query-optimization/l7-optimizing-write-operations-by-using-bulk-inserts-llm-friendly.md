---
title: Optimizing Write Operations by Using Bulk Inserts
lesson_number: 7
skill: query-optimization
kind: video_script
word_count: 1272
date_updated: 2025-05-25
learning_objectives:
  - Identify benefits and use cases of bulk inserts
  - Identify the overhead and benefits of indexing in write operations
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/query-optimization
  lesson: https://learn.mongodb.com/learn/course/query-optimization/query-optimization/enhance-read-and-write-operations?page=3
---

1. When optimizing query performance in MongoDB, it's essential to achieve a harmonious balance between read and write operations. Indexes significantly enhance read efficiency, but they can introduce overhead when handling high-volume writes.  To mitigate this, you can use bulk writes, which allow you to perform many writing operations in a single batch, reducing the performance impact. In this video, we'll explore how to leverage bulk writes to streamline data ingestion and maintain index efficiency. Let's get started!

2. As we’ve already discussed, indexes  can drastically improve query response times. However, they have unwanted effects when it comes to write operations.  Why? Well, each time a document is inserted, updated, or deleted,  MongoDB must also adjust the indexes to ensure they continue to accurately reflect the data in the collection.   This requirement means that every write operation carries additional overhead, which can impact performance.

3. So, when planning your database schema and indexing strategy, we need to consider this trade-off.

4. A simple way to enhance write performance is to limit the number of indexes to only those necessary for your application’s queries. This both reduces write overhead and simplifies maintenance.  But when we’re inserting large volumes of data, such as those generated from ETL processes, Data Warehousing, we should consider using bulk write operations as it may improve performance.

5. Bulk write operations allow you to perform multiple write operations in a single command and can significantly reduce the time needed to write data.  There are many benefits of bulk write operations. First, they minimize the number of network roundtrips, which reduces interaction with the server. It’s like filling a large commercial truck for delivery instead of sending several small vehicles.  Additionally, bulk writes reduce the server-side processing load, ensuring that resources are used more effectively. This results in a smoother, less resource-intensive process. Plus, with bulk operations, index updates are processed in batches, leading to improved performance and efficiency. Finally, bulk write operations can speed up availability of data for querying. This allows users and applications to retrieve and interact with data quicker.

6. MongoDB provides two primary commands for conducting bulk writes: .insertMany,  and bulkWrite.  Each caters to different needs and provides unique advantages.  insertMany() is the go-to solution for simple bulk insertions. It’s excellent for inserting batches of documents when additions are your primary task.  But bulkWrite is the superior choice if your operation involves mixing inserts, updates, and deletes.

7. By now, you should be familiar with the insertMany() command. If you need a refresher, check out our videos on CRUD operations in MongoDB.  In this video, we’re going to focus on the bulkWrite command.

8. The bulkWrite command is quite flexible. It allows us to execute a wide range of operations — including inserts, updates, and deletes — in a single request. This versatility helps optimize operations across different collections or namespaces and streamlines multiple tasks into one coherent process.

9. Let's look at how a typical bulkWrite command is structured. We’ll cover the most commonly used command fields only. For a full list of the command fields available, check out the MongoDB documentation.

10. To make it easier to see the entire syntax, let's look at the command in two columns so we can walk through each section.The bulkWrite command is run as an argument for the db.adminCommand. The first section is the operations array, specified as ops. This is where we can list the various insert, update, or delete tasks that we want to include in the bulk operation. For each operation, we specify the type, followed by an integer value. This integer value is tied to a collection, which we will go over in a moment.

11. Each of the operation types have varying fields to specify how to process the data. For example, an insert operation only includes a document, whereas updates and deletes include filtering documents to specify which documents to apply the update or deletes to. Updates also include an update modifier document that specifies the updates that will be applied.

12. After the operations array is the ns Info array. It's an array of namespaces, so it includes info on the database and collection.  For an operation in the ops array to be successful, the corresponding namespace must be found here. Remember that integer value next to the operation type? That value corresponds to the array index of a namespace in the array. So, the first namespace is 0, the next is 1, and so on.

13. After the operations and namespace info, we have the options section of our bulk write. Every bulk operation is unique. Here we can choose whether or not to require the operations to be run in an ordered fashion, we can specify a write concern for the operation, as well as additional options that we won't cover here.

14. Now that we have a general understanding of the syntax, let's look at a few examples that use the bulkWrite command. We’ll start with a simple example of using the bulkWrite command with a single collection in the MongoDB Shell.

15. First, we'll run a simple query looking for these two ids. As we can see here, there is information for the first ID, but it’s missing the market information, and no document exists for the second id. We can insert the missing document and update the other using this bulkwrite command. The first operation inserts data for the new document, and the second operation updates the document that was missing market info. It includes the filter and the update modifications. To make sure we are performing our insert and updates to the right collection, we specify the database and collection name for the NS Info field.

16. Once we execute the command, we get  metadata for the bulkOperation. There are no errors, and we can see that we inserted one document and updated one document.

17. Now, when we run our query again, we can see that the market has been updated for the first document, and the second document now exists.

18. We can also perform bulkWrite operations on multiple collections at a time.  For example, let’s say we want to keep track of all hosts in a separate collection for quick retrieval.  Let's add some basic host information to the document we just added. And while we do that, let's add an entry for the host in a new collection called hosts.

19. Our bulk write operation is very similar to the last one. The primary difference to be aware of is that our update has a value of zero, which corresponds to our first namespace listed here, and our insert has a value of 1, which corresponds to our new namespace.

20. When we execute the command, we get the familiar success message. Then, when we query for our corresponding documents, we can see that our updated document includes the host information, and our new collection contains the host entry that we just added.

21. By performing these operations using bulkWrite, we optimized the performance by executing multiple write operations in a single, efficient round trip to the database, reducing latency and improving throughput.

22. Awesome work! We just performed bulk operations using bulkWrite on a single collection and multiple collections.  Bulkwrite is a great tool to have at your disposal, but keep in mind that it may not always be the best choice. When deciding between bulkWrite and .insertMany() , it's best to consider your operation needs.  insertMany() is the go-to solution for simple bulk insertions. It’s excellent for inserting batches of documents when additions are your primary task.

23. But if your operation involves a mix of inserts, updates, and deletes, bulkWrite is the superior choice.
