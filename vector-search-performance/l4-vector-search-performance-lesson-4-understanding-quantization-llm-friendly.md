---
title: "Understanding Quantization"
lesson_number: 4
skill: vector-search-performance
kind: video_script
word_count: 766
date_updated: 2024-04-01
learning_objectives:
  - "Explain how vector dimensionality drives index storage cost and RAM requirements."
  - "Describe how scalar (int8) and binary (int1) quantization reduce memory usage and the recall trade-offs involved."
  - "Compare applying automatic quantization at index creation versus ingesting precomputed quantized vectors."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-performance
  lesson: https://learn.mongodb.com/learn/course/vector-search-performance/vector-search-performance/understanding-quantization
---

1. You've got millions of vectors, a RAM limit, and a performance target to hit. Throwing more hardware at the problem will only get you so far.

2. In this video, we'll revisit why vector indexes demand so much RAM, and then look at quantization: a powerful lever you have for reducing that RAM requirement without changing your embedding model.

3. To understand quantization, we need to start with why vector indexes demand so much RAM. The numbers here are rough estimates — actual index size depends on your model, your data, and the HNSW configuration. But the numbers we use here are close enough to help you understand the scale of the problem.

4. Each vector is a list of floating-point numbers, one per dimension. At float32 precision, each dimension costs 4 bytes. At 1,024 dimensions, a single vector takes roughly 4 kilobytes. Multiply that across hundreds of thousands or millions of documents and the in-memory footprint grows fast.

5. Add the HNSW graph overhead on top, and a mid-sized production collection can easily push your index well beyond available RAM. As we saw earlier, that's when page faults and unpredictable latency follow.

6. So what can we do about it? That's where quantization comes in.

7. In general, quantization reduces the number of bits used to represent each dimension value. The index itself doesn't get smaller, but the amount of RAM it needs does. You're trading a small amount of precision for a meaningful reduction in memory requirements.

8. It's similar to audio bit depth. A 32-bit audio file captures more nuance than an 8-bit one, but for most listeners, the tune is still recognizable.  You're giving up some fidelity in exchange for a much smaller working footprint.

9. MongoDB Vector Search supports two approaches. Scalar quantization and binary quantization.

10. Let's talk about scalar quantization first. Scalar quantization, or int8, stores each dimension as a 1-byte integer instead of a 4-byte float.  That's a 4x reduction in the vector values themselves, which works out to roughly a 3.75x reduction in RAM once you account for the HNSW graph, which isn’t compressed.

11. Binary quantization, or int1, goes further: each dimension is stored as a single bit, giving you a 32x reduction in raw vector size and a roughly 24x reduction in RAM with the graph included.

12. mongot holds the quantized vectors and the HNSW graph in search index memory, while the full-precision vectors are stored in mongot's own disk structures and read back transiently during rescoring.  For binary quantization, those full-precision vectors serve an additional purpose: after the initial search, MongoDB uses them in a rescoring step to re-rank the top candidates before returning results to your application.

13. MongoDB gives you two ways to apply quantization. You can let the index handle it automatically, or you can ingest precomputed vectors that are already quantized. We'll cover both approaches in the next video.

14. As we alluded to earlier, quantization isn't free. Because you're storing less information per dimension, the similarity scores computed during search become less precise. That reduced precision can lower recall, meaning your search may return fewer of the true nearest neighbors to your query.

15. The degree of impact on quality depends on which type of quantization you use.   Scalar quantization has a modest effect and tends to maintain high recall in practice.

16. Binary quantization is more aggressive: the precision loss can be significant. This is why it includes a rescoring step that uses full-precision vectors on disk to recover most of the accuracy the initial binary search trades away. For some applications, the tradeoff in quality is worthwhile due to the significant reduction in memory requirements.

17. The other factor is your embedding model. Some models are trained with quantization in mind, and they hold up much better under binary compression than general-purpose models. If you're applying binary quantization, using one of those models gives you better results.

18. So that's the full picture: you have a RAM problem, quantization is your lever, and the choice between scalar and binary comes down to how aggressively you want to compress and how much recall you're willing to trade.

19. Awesome job! Let’s take a moment to recap what we have learned.

20. Vector indexes are memory-hungry because float32 precision adds up fast at scale. Quantization solves this by reducing the bits per dimension:  scalar quantization cuts RAM by roughly 3.75x, and binary quantization cuts it by roughly 24x, with a rescoring step to keep accuracy in check. The trade-off is some precision loss, which is more pronounced with binary, especially on models not designed for it.

21. Regardless of what type of quantization you choose, you can apply it automatically via the index or ingest precomputed vectors.
