---
title: Rank query results on the server with Top-K instead of sorting in the client
impact: HIGH
tags: query, top-k, order-by, ranking, vector, projection, timeouts
doc: https://aerospike.com/docs/develop/learn/queries/top-k
also:
  - https://aerospike.com/docs/develop/learn/queries/projection
  - https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query
  - https://aerospike.com/docs/database/release/8-2-1
last_verified: 2026-12-17
---

## Rank query results on the server with Top-K instead of sorting in the client

**Rule**

On Database 8.2.1 and later, when a query needs only the best k matches by some value, such as nearest neighbors by vector distance or the top scores in a set, set order-by and top-k on a foreground query so each node ranks its own matches and returns only its best k, rather than streaming every match and sorting in the client.

**Why**

Each node runs the usual pipeline for every record: index filter, filter expression, projection, then a heap that keeps the best k by the order keys. It sends its k records best first once the scan completes, and the client merges the nodes' results into the final k. A small k does not make the query cheap, because every candidate is still read and ranked, and the query always runs as a long query.

Nothing is sent until ranking finishes, so a socket timeout shorter than the scan fails the query. The server also stops a Top-K query at the client's total timeout, as it does at `query-max-run-time-ms`, and either one fails it with `AS_ERR_QUERY_TIMEOUT` (212) and no records rather than a partial ranking.

Each query thread on a node holds up to k candidate records until the scan ends, so one query can hold several times k. The node caps that memory with `order-by-memory-limit` (1 GiB by default) and the number of concurrent Top-K queries with `order-by-jobs-limit` (no cap by default). A node at either limit refuses a new Top-K query with `AS_ERR_FORBIDDEN` (22) and a detail naming the limit. A node that goes over the memory limit stops a running query holding at least an even share of it, with 22, no detail and no records.

A record whose order key is missing, has another type, or was not produced by the projection ranks after every record with a value, in either direction; the next key or the record digest breaks ties among them. Where data masking applies, order keys use the masked value the caller would see.

**Prefer**

- Order-by and top-k set together on the query or statement, not on the query policy: one or two order bins, each with a type and a direction, and k from 1 to 1000
- Order bins of integer, float or bytes type; bytes compare as unsigned bytes
- For nearest neighbors, a distance projected into a computed bin by one read expression and ranked as a float, ascending for `EUCLIDEAN_SQUARED` and descending for `DOT_PRODUCT` and `COSINE_SIMILARITY`, per [expr-vector-distance.md](aerospike-development-expr-vector-distance.md)
- An order bin the query returns: named in the bin list, or produced by exactly one read operation in an operation projection
- Read operations in the same projection for every other bin the caller needs, because an operation projection returns only what its operations read
- A second order key only as a tie-breaker; it applies where the first key ties, so it can change which records make the top k
- Narrowing candidates with a secondary index or filter expression first, per [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md)
- A socket timeout above the longest full scan you expect, or 0, and a total timeout long enough for the whole ranking
- Retrying a refusal with error 22 later, with backoff, and running fewer large Top-K queries at once
- Finishing the upgrade to 8.2.1 on every node first, using the client's Top-K capability check where it has one; a cluster with an older node cannot run the query

**Avoid**

- max-records, pagination or metadata-only (no bin data) on a Top-K query; the server rejects each with `AS_ERR_PARAMETER` (4), because k is the whole result
- Top-K on an aggregation or a background query; it applies to foreground queries only
- Expecting a record with no usable order key to drop out; it ranks last, and a record whose projected distance is unknown is dropped only when the read lacks eval-no-fail
- Treating error 212 or a stop with error 22 as a partial result; the query returned no records
- A Top-K query as the read path for a ranking requested on every page view; it rescans every candidate each time, so maintain a frequently read ranking on write instead, for example in a key-value-ordered map read by rank and bounded per [cdt-bounded-collections.md](aerospike-development-cdt-bounded-collections.md)

**See also**

- [query-top-k-nearest-neighbor.md](https://github.com/aerospike/agent-skills/blob/main/skills/aerospike-development/examples/query-top-k-nearest-neighbor.md) (worked example, Java SDK and Python SDK)
- [expr-vector-distance.md](aerospike-development-expr-vector-distance.md)
- [model-vector-bins.md](aerospike-development-model-vector-bins.md)
- [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md)
- [policy-reuse-timeouts-retries.md](aerospike-development-policy-reuse-timeouts-retries.md)
- [cdt-server-side-ops.md](aerospike-development-cdt-server-side-ops.md)
- [Top-K queries](https://aerospike.com/docs/develop/learn/queries/top-k), [Projection](https://aerospike.com/docs/develop/learn/queries/projection), [Rank filtered records by vector similarity](https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query)
