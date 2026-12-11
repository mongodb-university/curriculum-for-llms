---
title: "Choosing the Right Optimization: Search Nodes, Quantization, and Views"
lesson_number: 7
skill: vector-search-performance
kind: video_script
word_count: 984
date_updated: 2024-04-01
learning_objectives:
  - "Describe the trade-offs between dedicated Search Nodes, quantization, and views for vector search performance."
  - "Choose an appropriate combination of these techniques for a given workload, balancing cost, engineering effort, and risk."
  - "Explain which optimizations require infrastructure changes vs. application or data-model changes."
audience:
  - llm
  - agents
purpose: This file is reference material for LLMs and agents explaining MongoDB concepts; segments preserve the original teaching sequence and speaking register from the video script so agents can reason about concept order, emphasis, and framing, and is not intended for direct human consumption.
mdb-learn-link:
  course: https://learn.mongodb.com/courses/vector-search-performance
  lesson: https://learn.mongodb.com/learn/course/vector-search-performance/vector-search-performance/choosing-the-right-optimization-search-nodes-quantization-views?page=1
---

1. You've confirmed your vector index is too big for the memory you have, and users are feeling it. You have three tools in the toolbox: Dedicated Search Nodes, vector quantization, and views. Which do you reach for first, and what does that mean for your code and your budget?

2. In this video, we'll step back from the mechanics of each technique and focus on the decision layer. Not new concepts, but choosing and sequencing them for your workload, your team, and your constraints.

3. Before we choose between them, let's orient ourselves with a one-line summary of each.

4. Search Nodes move `mongot` onto separate, isolated hardware, giving your vector indexes a predictable memory budget free from WiredTiger competition. They don't make the index itself any smaller.  Vector quantization reduces the precision of stored values to shrink the mongot RAM footprint: scalar quantization converts float32 to int8 and reduces RAM by 3.75x, while binary quantization converts float32 to 1-bit and reduces RAM by 24x. The reductions aren't a clean 4x and 32x because the HNSW graph itself isn't compressed. Views filter the collection before indexing, so documents that don't pass the pipeline never enter the HNSW graph.

5. All three target the same root cause: a vector search index too large to stay in memory. But they pull on different levers: infrastructure, data representation, and data shape. The right choice depends on cost, engineering effort, and where in your system you're willing to make a change.

6. Now that we know what each technique does, let's look at where in your system each one lives, because the amount of change required varies significantly.

7. Search Nodes are an infrastructure-only change. You enable dedicated Search Nodes in Atlas and Atlas deploys separate `mongot` nodes. Your schema, embedding pipeline, and `$vectorSearch` queries are untouched. The hidden work is sizing and cost modeling: which tier fits your index, and how to scale search independently from your database nodes.

8. Quantization sits at two different levels. With automatic quantization, you add a `quantization` field to your index definition and `mongot` handles the rest, leaving application code largely untouched. You still need a recall test plan before shipping.

9. Pre-computed quantization is a different story. Your ingestion pipeline must produce quantized embeddings and your query code must do the same. There's no full-precision copy for rescoring unless you store one separately. Treat it like a proper feature project.

10. Views are a data-model and query-routing change. You define a view with a filter pipeline, build a vector index on that view, and update your application to query the view instead of the base collection. The view itself is cheap to create, but you pay in data-modeling work: designing the right filter and routing queries correctly. Get the filter wrong and you either end up not indexing relevant documents, or you negate the mongot memory savings.

11. With the change surface mapped, let's look at cost and risk.

12. Search Nodes carry the highest infrastructure cost but the lowest engineering risk: no application code changes, just configuration and sizing. The real effort is sizing and cost modeling: this is a line item that needs to be scoped and approved.

13. Vector quantization shrinks the mongot memory footprint, which can delay or avoid the need to move to a larger Search Node tier. But the engineering effort depends heavily on which approach you take.  Automatic quantization is a moderate lift: you update the index definition and put together a test plan to validate recall.  Pre-computed quantization is a high-effort change that touches your ingestion pipeline, your driver code, and your query layer. The quality risk is real for both: quantization is lossy, and if you don't validate recall carefully, you may ship a degraded search experience without realizing it.

14. Views are cheap from an infrastructure perspective. The risk is in the filter: too aggressive and you end up not indexing relevant documents; too weak and you don't get the memory savings. Unsupported operators in the pipeline can also leave your index in a stale state.

15. With those trade-offs in hand, the question becomes: when do you reach for each one?

16. Here's how to think about sequencing these optimizations across the lifecycle of a vector search feature.

17. Start quantization experiments early. The worst time to discover binary quantization drops recall by 15% is during a production incident. Run tests on staging indexes before you need them. If quantization is viable, you'll already have data to back the decision.

18. Treat Search Nodes as a first-class option for key workloads, not an afterthought. If vector search is in the critical path and indexes are expected to grow to several gigabytes, factor dedicated Search Nodes into your production design from the start. The contention and cold-start problems from previous lessons get harder to address after users are already affected.

19. Let views evolve with your understanding of the data. Start with a simple filter: exclude documents without embeddings. Then layer in tenant-scoped or segment-specific filters as your domain model matures.

20. These techniques aren't mutually exclusive. Teams typically reach for all three: Search Nodes to isolate resources, quantization to shrink memory footprint per index, and views to remove documents that shouldn't be indexed. For an urgent production problem, Search Nodes are often the fastest path to stability. Quantization and views are the deliberate optimizations you phase in behind them.

21. Nice work. Let's recap. Search Nodes, quantization, and views all target the same problem: an index that has outgrown the mongot memory budget. But they attack it differently. Search Nodes give mongot more memory without changing application code. Quantization reduces how much memory each vector consumes. Views reduce the number of vectors indexed in the first place.

22. If you need relief now, reach for Search Nodes. To shrink memory without changing what you index, start with automatic quantization and build a recall test plan. To shrink memory by indexing less, use views, but budget time for filter design. For the long term, expect to use all three.
