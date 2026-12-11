---
title: Single Collection Pattern
lesson_number: 1
skill: schema-design-optimization
kind: video_script
word_count: 796
date_updated: 2024-01-08
learning_objectives:
  - Define the Single Collection pattern
  - Identify when to use the Single Collection pattern
  - Implement the single pattern collection
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/schema-design-optimization
  lesson: https://learn.mongodb.com/learn/course/schema-design-optimization/schema-design-optimization/optimize-your-schema
---

1. When using our bookstore app, we know many entities will be queried frequently, like reviews, user information, and related books. To optimize overall performance, we want to use as few queries as possible and avoid $lookup operations.

2. Embedding these entities in a single document is not an option since this will either result in an unbounded array or exceeding the 16MB document size limit.

3. However, storing these entities in different collections can impact performance since we’ll need to use expensive $lookup operations or multiple queries to retrieve the data.

4. So, what do we do? In this case the Single Collection pattern is a solution to consider. The Single Collection pattern groups related documents of different types into a Single Collection.

5. This makes data retrieval more efficient by avoiding multiple queries when reading related documents that aren’t embedded. It also helps avoid expensive $lookup operations to retrieve data from entities that live in different documents.

6. The Single Collection pattern is particularly useful for modeling many-to-many relationships, where we are concerned about data duplication and embedding isn’t a good option. It can also be used for one-to-many relationships. Real world use cases for this pattern include a catalog of product items or an online shopping cart.

7. The Single Collection Pattern has two variants, the first applies to many-to-many relationships and the second applies to one-to-many relationships. Let’s take a look at what each variant might look like in our bookstore application to help us build a books catalog.

8. The first variant uses an array of references and a document type field, allowing us to model both one-to-many and many-to-many relationships.

9. In our bookstore example we have three collections, one for each entity used to model the books catalog feature: *Reviews, Users* and *Books*. Let’s apply the Single Collection pattern to one book.

10. To implement the Single Collection pattern we first need to add a docType field to each document. This will allow us to query the documents by type as if they were entities living in separate collections. You may recognize this implementation detail from another pattern known as the inheritance pattern. Next, we add the relatedTo field. This will help model the relationships between documents in the new collection using an array of references. All the documents in our example are related to the same book_id and the book document points to itself. Now we just need to move the documents to the *Books Catalog* collection.

11. To complete the implementation of the Single Collection pattern, we have to create an index on the relatedTo array to support our application queries.

12. We can now easily retrieve all documents related to the specified book as shown here

13. We can also query all documents for a given docType. For example, here we’re querying for all the reviews given to a book.

14. The second variant of the Single Collection pattern uses an overloaded field. A field is overloaded when it is used for another purpose other than its original intent. In this case, we’re using the field to identify the documents in the single collection and also to enable efficient queries. Hence the term overloaded. This variant is used to model one to many relationships only.

15. Let’s look at an example of using the single collection pattern to model a one to many relationship. In our bookstore app we want to model the relationship between books and reviews. To do this, we add and overload the single collection id field. The book documents will use the book id in the overloaded field. For the review documents, the single collection id field value will be overloaded using both the book id and the review id separated by a slash. Now, let's move our documents to the *Books Catalog* collection.

16. Finally we need to create an index for the single collection id to support the application queries.

17. Now that we have implemented the second variant of the Single Collection pattern. Let's see how to query the single collection using the sc id field.

18. First we will use a regular expression to query all documents starting with bookId. Here’s what that looks like.

19. Now we will update the regular expression to filter out the book document and get only the related reviews. Check it out.

20. Nicely done. Let's recap what we learned about the single collection pattern. The Single Collection pattern groups related documents of different types into a single collection . It is useful for modeling many to many relationships when embedding is not a good option and it can be used to model one to many relationships.

21. We learned how to implement the two variants of the Single Collection pattern. First, we can use a document type field and an array of related documents. This is useful for modeling many to many relationships. When modeling one to many relationships we have an additional option using an overloaded field. Great job! See you in the next lesson!
