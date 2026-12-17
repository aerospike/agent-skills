---
title: Write SDK query filters an index can serve, and refuse silent full scans
impact: HIGH
tags: query, secondary-index, optimizer, ael, developer-sdk, scan
doc: https://aerospike.com/docs/develop/learn/queries/query-optimizer
also:
  - https://aerospike.com/docs/develop/learn/queries/secondary-index
  - https://aerospike.com/docs/develop/client/sdk/concepts/ael/
last_verified: 2026-12-17
---

## Write SDK query filters an index can serve, and refuse silent full scans

**Rule**

On Database 8.2.0 and later, a Java SDK or Python SDK query whose filter is AEL text lets the server choose the most selective readable secondary index, so write that filter in shapes an index can serve and turn off the scan fallback on every query that must use an index, because by default a query with no usable index reads every record in the set and still returns correct results.

**Why**

The SDK sends the query's AEL in a planning request, the server returns a plan naming the index, and the SDK then runs the query on it, with the rest of the filter checked per record. That happens on every execution; there is no plan cache across executions. Naming the index in a hint does not skip the planning request, because the name travels inside it; only an explicit index filter does.

The server picks the readable index where the fewest records share each indexed value (`entries_per_bval`), preferring one scoped to the query's set. Its statistics refresh when the index is created, at startup and hourly. An index that is still building is never chosen, but readability is checked on the node that plans the query, so a plan can name an index another node has not finished, which returns `AS_ERR_SINDEX_NOT_READABLE` (203). A query uses one index; there is no intersection or union, and no algebraic rewriting, so `$.price * $.qty` does not match an index defined on `$.qty * $.price`.

When no readable index can serve the filter, the SDKs' default behavior (allow scans with where) runs the query against the primary index, and nothing in the results shows it. With that setting off, the query fails with `AS_ERR_SINDEX_NOT_FOUND` (201) instead. A per-query setting overrides the session's. The setting applies only to AEL filters that the server plans: a filter built with builder expressions, a background query, a legacy-client query and an AEL filter from the Rust or Go client never reach the optimizer, and without an explicit index filter they scan.

When the plan proves no record can match, such as a contradictory `and` on one bin, the SDKs raise `AS_ERR_FILTERED_OUT` (27) instead of returning an empty result.

**Prefer**

- AEL filters on SDK queries, so the server picks the index, with indexes created on the bins and paths those filters use per [query-sindex-by-access-path.md](aerospike-development-query-sindex-by-access-path.md)
- The scan fallback turned off, for the session or for one query, on every query that must be served by an index, so a missing or dropped index fails with 201 instead of reading the whole set
- Indexable predicates: equality on an integer, string or blob (string literals under 2,048 bytes), an integer range, a geospatial compare, list and map containment, nested paths of up to seven steps, and an expression written exactly as an expression index defines it
- An indexable predicate joined with `and` to any part an index cannot serve; that part is checked per record
- An explicit index filter for short, high-rate queries, which skips the planning round trip, and for background queries, which do not use the optimizer
- Handling 27 from a planned query as a result that no record can match
- Waiting until a new index reports readable on every node before depending on it

**Avoid**

- Leaving the scan fallback on for production queries that assume an index; a dropped index keeps returning correct results while every query reads the whole set
- A whole filter an index cannot serve: `!=`, regex, a float or boolean comparison, a string range, a bare top-level `or` or `not`, or an operation on a bin such as `$.name.upper() == 'x'` without an expression index defined exactly that way
- Expecting two indexes to combine for one query
- A builder-expression filter, or a bin-name hint where an SDK still has one, when the query should use the optimizer; both bypass it, and a bin-name hint with an AEL filter scans the set
- The strict index hint; it is deprecated in both SDKs, so turn off the scan fallback instead
- Expecting an AEL filter from the Rust or Go client, or any legacy-client query, to choose an index; name it with an explicit index filter

**See also**

- [expr-ael-text.md](aerospike-development-expr-ael-text.md)
- [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md)
- [query-sindex-by-access-path.md](aerospike-development-query-sindex-by-access-path.md)
- [query-top-k-ranking.md](aerospike-development-query-top-k-ranking.md) (the optimizer picks the index before ranking)
- [Query optimizer](https://aerospike.com/docs/develop/learn/queries/query-optimizer), [Secondary index queries](https://aerospike.com/docs/develop/learn/queries/secondary-index)
