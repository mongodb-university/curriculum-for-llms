---
title: "Working with multiple collections using $lookup"
lesson_number: 4
skill: fundamentals-of-data-transformation
kind: video_script
word_count: 1102
date_updated: 2025-02-27
learning_objectives:
  - "Understand the function of the $lookup and $set stages"
  - "Create a pipeline that makes use of $lookup and set $stages (end of badge lab)"
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/fundamentals-of-data-transformation
  lesson: https://learn.mongodb.com/learn/course/fundamentals-of-data-transformation/fundamentals-of-data-transformation/working-with-multiple-collections-using-lookup
---

1. At MongoDB, we have a guiding principle: "Data that is accessed together should be stored together."

2. However, sometimes we may have to store frequently accessed data in separate collections. For example, you may choose to divide data to optimize read and write operations. Or perhaps data privacy or security policies might require certain data types to be stored separately. So how can you combine data from multiple collections and keep your queries and application logic simple?

3. Luckily, MongoDB aggregation pipelines can help you do this.

4. In this video, we’ll discuss how you can use the $lookup stage to combine data from multiple collections. We’ll also discuss how to use the $set stage to transform and structure data.

5. The $lookup stage in MongoDB lets you combine data from the aggregation pipeline’s input collection with data from a second collection. This results in documents that combine data from the input collection and the joined collection. These documents are then passed along to the next aggregation stage.

6. To better understand how the $lookup stage works, let’s look at it in action.

7. As you may recall, we’ve been building an aggregation pipeline which tracks orders from a collection named sales, with documents like this. These documents record all of the books sold to a specific customer on a particular date.

8. Imagine we want to include a recommendations feature. To do this, we need to identify customers who have purchased books with a specific genre. In this example, we will look for customers who bought children’s books from us. We’ll also identify what books they have purchased in that genre so we can send them recommendations by email.

9. To do this, we’ll join customer names and email addresses from a second collection, called ‘customers’, with our sales collection data.

10. The documents in the customers collection look like this. These documents contain the customer’s first and last names, email address, city and state, and any purchases the customer has made. These sales are referenced by their corresponding ObjectIDs in the sales collection. The ObjectId for the customer document is referenced in those same sales documents.

11. Let’s use the $lookup stage to combine data from the two different collections. We’ll look up the customer details from our customers collection. We’ll use the value of the “customer” field in our input documents. This value corresponds with the unique “_id” field in the documents of the “customers” collection. Finally, we’ll join that data to our input documents as an array named “customer_details”.

12. If we ran the pipeline with only the $lookup stage, the documents we received would look like this. The “customer_details” array adds a lot of information to our output, which already contains much more data than we need. We should avoid sending unnecessary data across the pipeline because it can complicate logic and impact performance.

13. Remember: We want to identify customers who have purchased children’s books. Once we’ve identified these customers, we need their name, email address, and what children’s books they have purchased. Clearly, we need to further transform our data!

14. To help us transform the data, we’ll unwind the newly added “customer_details” array so we can directly access the fields. This will allow for a simpler $project stage at the end of our pipeline.

15. Now that we’ve got that done, we need to filter for documents that have a genre of children’s literature.

16. To do this, we’ll use the $set stage.

17. The $set stage allows you to transform your data by adding new fields or updating existing fields within a pipeline.

18. In our $set stage, we’ll create a new field named “childrensBooks” using $filter to extract books with the genre "Children's literature" from the books array. This field will be created for all of our output documents, but only those that contain children’s books will have data in the field. The rest will have a value of null. The $filter operator uses the following parameters: input, which describes what we’re filtering (in our case, the books array). as (which allows us to create a variable for our filter, which we’ll call “book”). And cond, which allows us to specify a condition that an element of the array must meet. In this case, we use an equality expression. For each “book” variable created, we’ll evaluate whether it meets the condition we specify. In this case, we want to check if the genre of the book matches “Children’s literature”.

19. When we run this pipeline, we get documents which include our sales records, the customer details from the customer associated with the sale, and the newly created childrensBooks field. This field is only populated if the sale includes a children’s book. This document contains a children’s book and has data in the “childrensBooks” field. However, this pipeline will also output sales documents that contain NO children’s books which isn’t very useful for us.

20. Let’s add in a simple $match stage requiring that any documents output after this stage must NOT have an empty array value or null for the childrensBooks field.

21. Now our pipeline only shows us sales records when the customer purchased a children’s book.

22. Finally, we’ll use a $project stage. This project stage will: remove the “_id” field from the output documents, combine the customer’s first and last name into a single string, include the customer’s email, and the childrensBooks field we created with our $set stage. By including the three fields that we want, everything else will be excluded by the $project stage.

23. Our aggregation pipeline is finished! Let’s see what we get when we run it.

24. And look at that, we have exactly what we wanted. There’s now one document for each customer who has purchased children’s books from us. This document includes their name, email address, and what children’s books they have already purchased.

25. Great work! Let’s review what we’ve learned in this video.

26. The $lookup stage joins two different collections and adds matched documents as an array.

27. The $set stage adds new fields, or updates existing fields in your pipeline documents.

28. We also created an aggregation pipeline using these stages.

29. See you in the next one!
