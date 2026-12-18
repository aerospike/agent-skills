---
title: Design secondary indexes for query paths—not for every column
impact: HIGH
tags: query, secondary-index, cardinality
doc: https://aerospike.com/docs/develop/learn/queries/
also:
  - https://aerospike.com/docs/database/learn/architecture/data-storage/secondary-index
last_verified: 2026-12-17
---

## Design secondary indexes for query paths—not for every column

**Rule**

Use secondary indexes for predicates that match a **planned query path** at sensible cardinality. Do not index high-cardinality values (for example unique UUIDs per row) as a substitute for a primary key redesign. Prefer primary-key access when the key is known.

**Why**

Indexes have memory and write-amplification cost. Wrong index choices yield large candidate sets and slow queries. Aerospike’s fastest path remains direct primary-key access.

**Prefer**

- Modeling that answers “how do I look this up?” with PK when possible
- Indexes on fields that partition the key space usefully for queries
- The `integer` key type when indexing integer values on Database 8.2.0 and later; `numeric` is a deprecated alias that still works but logs a warning, and existing indexes need no rebuild

**Avoid**

- “Index everything” patterns carried over from relational databases
- Dropping an index without checking the queries that use it: a Java SDK or Python SDK query with an AEL filter moves to another index or, by default, silently scans the set, and a query that names the index fails with `AS_ERR_SINDEX_NOT_FOUND` (201) or `AS_ERR_SINDEX_NOT_READABLE` (203); see [query-optimizer-index-selection.md](aerospike-development-query-optimizer-index-selection.md)

**See also**

- [query-sindex-by-access-path.md](aerospike-development-query-sindex-by-access-path.md) (order access paths, then add indexes)
- [query-optimizer-index-selection.md](aerospike-development-query-optimizer-index-selection.md) (index selection for SDK queries)
- [policy-send-key.md](aerospike-development-policy-send-key.md) (when query results must return stored user keys)
- [model-access-paths-denormalization.md](aerospike-development-model-access-paths-denormalization.md)
- [single-record-operations.md](aerospike-development-single-record-operations.md)
