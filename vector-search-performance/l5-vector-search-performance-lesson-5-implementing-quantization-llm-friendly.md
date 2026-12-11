---
title: "Implementing Quantization"
lesson_number: 5
skill: vector-search-performance
kind: video_script
word_count: 1224
date_updated: 2024-04-01
learning_objectives:
  - "Implement automatic quantization in a MongoDB Vector Search index definition."
  - "Store pre-computed quantized vectors as BSON binary values and create a vector index over them."
  - "Query a pre-computed vector search index using BSON binary query vectors."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-performance
  lesson: https://learn.mongodb.com/learn/course/vector-search-performance/vector-search-performance/implementing-quantization
---

1. You know quantization can dramatically shrink your search index memory. Now let's actually build it.

2. In this video, we'll look at the two approaches to applying quantization in MongoDB Vector Search: automatic quantization and pre-computed quantization.

3. Before we write any code, let's quickly orient around the two approaches we'll be implementing.

4. With **automatic quantization,** you store raw float vectors in MongoDB as you normally would and add a `quantization` field to your index definition. `mongot` handles the quantization at index build time, requiring no changes to your ingestion pipeline, and it works on existing collections right away.

5. With **pre-computed quantization**, you quantize the vectors before they ever reach MongoDB. The quantized vectors are stored directly in your documents, which reduces both the disk footprint in `mongod` and the RAM the index needs in `mongot`. We'll get into the specific packages and serialization format that makes this possible when we implement that approach.

6. Both approaches share the same client setup, so let's look at that first. `pymongo` is our MongoDB driver for Python, and `voyageai` is the SDK for Voyage AI, MongoDB's embedding provider, which we'll use to generate vectors. The client setup is identical for both approaches; the difference is in how embeddings are generated and stored, which we'll see as we work through each one.

7. Now that we're set up, let's look at the first approach: automatic quantization.

8. For this, we’ll call Voyage AI's embed method with our list of descriptions, getting back a list of full-precision float vectors, and inserting them into MongoDB as-is. Nothing unusual here.

9. The quantization happens in the index definition. Notice the `quantization` field: That single `"quantization"` field is all it takes. It accepts either `"binary"` or `"scalar"`; we're using binary here, but you can swap in `"scalar"` for a more conservative reduction in precision.

10. When `mongot` builds the index, it reads the float32 vectors from your documents and quantizes them at index time. Your documents stay untouched: full-precision vectors remain on disk in `mongod`. What changes is the index mongot builds: storing quantized vectors instead of full-precision vectors produces smaller index files, which require less physical memory to load and maintain.

11. With binary quantization specifically, `mongot` retrieves the full-precision vectors from disk to rescore candidates before returning results. With scalar quantization, the full-precision vectors on disk are only used during exact or ENN search.

12. One thing to keep in mind: automatic quantization only applies when the stored vectors are floats, either as plain arrays or BSON BinData float32.  If a document's field contains int8 or int1 BinData vectors, MongoDB will silently skip that vector entirely rather than indexing it. The index is still built, but those documents contribute nothing to it.

13. Before we look at pre-computed quantization, we need to understand the storage format that makes it possible: BSON BinData vectors.

14. BinData is a BSON data type for storing binary data. MongoDB introduced a specific subtype for vectors, subtype `hex nine`, designed to store embeddings in a compact binary format. Rather than encoding each dimension as a text-readable float, BinData packs the vector values directly into a binary byte sequence that MongoDB can read and deserialize much more efficiently.

15. binData supports three element types: `float32`, `int8`, and `int1`, each determining how many bits are used per dimension and how much space the vector occupies in storage.

16. Now that we understand BinData, let's put it to use. With pre-computed quantization, we quantize the vectors before they ever reach the database.

17. That means we need two additional imports: `Binary` and `BinaryVectorDtype` from `bson.binary`.

18. We'll now define two helper functions. The first one, `generate_embeddings`, is used to create embeddings at a specified data type using the voyage AI embed method. Note that we are passing `output_dtype="int8"` to instruct the model to return integer values directly instead of floating-point values.

19. The second helper function, `generate_bson_vector`, takes an `int8` vector along with its type and serializes it to `BinData` using the `Binary.from_vector()` method imported earlier.

20. With our helper functions in place, let's put them to use. First, we call generate_embeddings to turn each text description into a 1024-dimensional int8 vector using the voyage-4 model. This is where quantization happens -- voyage-4 is a quantization-aware trained model, meaning it produces quantized int8 vectors directly rather than requiring a separate quantization step. After that, we call generate_bson_vector which converts each of those int8 vectors into MongoDB's binary vector format, BinData subtype hex-nine. Storing vectors in this format allows MongoDB to store them more efficiently on disk compared to standard float arrays. Next, it builds a list of documents where each original record is merged with its corresponding embedding_int8 field holding that BinData vector.  Finally, we bulk‑insert all of these documents with quantized vectors  into the collection so they’re ready for vector search.

21. Now let’s look look at the index definition to see if we need to change anything: There's no `quantization` field here. MongoDB sees int8 BinData in the document and indexes it directly, with no index-time quantization step needed because the vectors are already quantized.

22. The trade-off compared to automatic quantization is that there's no full-precision copy stored anywhere, so rescoring isn't available. If you need rescoring, the pattern is to keep a separate float32 field and apply automatic binary quantization on that field instead.

23. Querying against a pre-computed BinData index requires one important extra step compared to a standard vector search: the query vector must be in the same BinData format as the stored vectors. Let’s take a look at what this looks like in practice.

24. Similar to earlier, when we generated vectors for the documents, but this time we specify the query, set the input type to query, and set the output dtype to int8 to match our documents’ dtype. We’ll also have to serialize our query using the binary from vector method.

25. Once that is completed, you use it in the vector search stage as usual by supplying it as the query vector field value.

26. Now that we've implemented both approaches, let's talk about when to choose each one.

27. Start with automatic quantization. It's the lowest-friction path to reducing the RAM and page fault problems we identified in the diagnostics lesson. You don't need to change your ingestion pipeline, you don't need a special driver version, and it works on existing collections right away. That makes it the right first move in most situations.

28. Move to pre-computed quantization when mongod storage is also a concern. Just know that it comes with real pipeline complexity: you need a supported driver, a serialization step to convert vectors to BSON BinData format before ingestion, and matching BinData formatting on every query vector.

29. One last thing on the recall side: quantization is lossy by definition, and how much recall you lose depends on which type you use and how well your model handles quantization. Before deploying either approach to production, validate your recall by comparing ANN search results against ENN search results on a representative sample of queries. If recall drops more than you're comfortable with, scalar is the safer fallback over binary.

30. Nice work. You've implemented both quantization approaches, seen how BinData vectors work, and learned how to query against a pre-computed index. Whichever approach you use, validate your recall before going to production.
