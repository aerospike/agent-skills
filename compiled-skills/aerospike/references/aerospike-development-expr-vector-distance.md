---
title: Compute vector similarity on the server with a distance expression
impact: HIGH
tags: vector, embeddings, expressions, similarity-search, projection
doc: https://aerospike.com/docs/develop/expressions/vector
also:
  - https://aerospike.com/docs/develop/data-types/vector#distance-and-ranking
  - https://aerospike.com/docs/develop/learn/queries/projection
  - https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query
last_verified: 2026-12-17
---

## Compute vector similarity on the server with a distance expression

**Rule**

On Database 8.2.1 and later, compute the similarity between a stored vector bin and a query vector with a vector distance expression on the server, either as a filter or as a read expression that returns the score, rather than reading vectors back to score them in the client. Build it with the client's expression builder, because AEL has no distance function.

**Why**

A distance expression compares one vector bin with a constant query vector and evaluates to a float, so a candidate costs one number on the wire instead of its whole vector, about 6 KB at 1,536 float32 dimensions. The query vector is fixed for the expression; it is not a bin reference.

When the stored value is missing, is not a valid vector, or differs from the query vector in element type or dimension count, the expression has no value for that record and the request still succeeds. A filter treats that as false. A query projection leaves the record out, and a read expression on a point read or batch entry fails with `AS_ERR_OP_NOT_APPLICABLE` (26), unless the read sets eval-no-fail, which returns the record with no value in the computed bin. A malformed query vector is different: it fails the whole request with `AS_ERR_PARAMETER` (4).

Cosine similarity computes both norms on every call, because a vector stores no norm. For unit-length embeddings, dot product gives the same ranking for less work. A zero-length vector has no direction, so cosine similarity scores it 0 rather than unknown.

By default the server accumulates float16, int32 and float32 distances in 32-bit precision; the `vector-distance-precision` service setting switches every distance to 64-bit, and float64 vectors always use 64-bit. A score can therefore differ in its last digits from the same calculation done in double precision in the client.

**Prefer**

- The metric's own direction: `EUCLIDEAN_SQUARED` is closer when smaller, so rank ascending and threshold with less-than; `DOT_PRODUCT` and `COSINE_SIMILARITY` are closer when larger, so rank descending and threshold with greater-than
- `DOT_PRODUCT` for embeddings normalized to unit length, and `COSINE_SIMILARITY` only when they are not
- A filter expression comparing the distance with a threshold when the question is which records are close enough
- A read expression that returns the distance under a response-only name, on a point read, a batch or a query projection, when the caller needs the score; read the distance, not the vector bin
- Eval-no-fail on that read expression when a record with a missing or mismatched vector should come back without a score, ranking last in a Top-K query per [query-top-k-ranking.md](aerospike-development-query-top-k-ranking.md), instead of being dropped or failing with error 26
- Narrowing candidates with a secondary index on another bin before the distance runs, per [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md); a distance filter alone evaluates every record in the set
- Finishing the upgrade to 8.2.1 on every node before sending distance expressions, using the client's capability check for vector support where it has one

**Avoid**

- A query vector whose element type or dimension count differs from the bin's; every record evaluates to unknown, so filters and projections drop them all without an error, and since client defaults differ, set the element type explicitly
- A query vector that is empty or holds NaN or infinite elements; the whole request fails with `AS_ERR_PARAMETER` (4)
- An all-zero vector as a placeholder for a missing embedding; it scores 0 under `COSINE_SIMILARITY` and `DOT_PRODUCT` instead of unknown, so it ranks among real results, whereas an unset bin drops out
- A secondary index over a distance expression; the server refuses one, so index the candidate set by other bins and rank by projected distance
- Comparing server scores with client-computed ones for exact equality in tests; allow for 32-bit accumulation

**See also**

- [model-vector-bins.md](aerospike-development-model-vector-bins.md)
- [query-top-k-ranking.md](aerospike-development-query-top-k-ranking.md)
- [model-client-api-choice.md](aerospike-development-model-client-api-choice.md) (read and write expressions, and error 26)
- [expr-compute-to-data.md](aerospike-development-expr-compute-to-data.md)
- [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md)
- [Vector expressions](https://aerospike.com/docs/develop/expressions/vector), [Projection](https://aerospike.com/docs/develop/learn/queries/projection), [Rank filtered records by vector similarity](https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query)
