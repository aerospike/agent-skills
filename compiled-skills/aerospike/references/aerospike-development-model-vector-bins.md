---
title: Store embeddings in a vector bin on Database 8.2.1 and later
impact: HIGH
tags: vector, embeddings, modeling, bin-types, similarity-search
doc: https://aerospike.com/docs/develop/data-types/vector
also:
  - https://aerospike.com/docs/develop/expressions/vector
  - https://aerospike.com/docs/develop/learn/queries/top-k
  - https://aerospike.com/docs/database/release/8-2-1#vector-bin-validation
last_verified: 2026-12-17
---

## Store embeddings in a vector bin on Database 8.2.1 and later

**Rule**

On Database 8.2.1 and later, store each embedding in a vector bin, built with the client's native vector type, so the server validates it on write and distance expressions and Top-K queries can score it. An embedding previously modeled as a List of floats should use a vector bin on 8.2.1; a client writes a List as a List, so the application has to read each one and rewrite it as a vector.

**Why**

A vector is a fixed-length array of one element type: a 6-byte header followed by packed little-endian elements, with no per-element type tag. That keeps it compact, and it lets the server check the whole value once on write. Distance expressions read only vector bins, so an embedding held as a List of floats or as bytes cannot be scored on the server at all.

The value is one unit. No operation changes part of a vector, and a vector cannot sit inside a List or Map, so whatever groups several embeddings has to be bins or records rather than a collection. No secondary index covers a vector bin either: an index on another bin narrows the candidates, and distance ranks them.

A distance expression compares the stored vector against a query vector of the same element type and dimension count. A record whose vector differs evaluates to unknown and drops out of a filter without an error, so a bin that mixes embedding models or element types loses records from search silently.

**Prefer**

- The element type the embedding model emits: float32 for most models, float16 to halve storage at some loss of precision, int32 for quantized embeddings, float64 only when the model needs it
- Sizing a vector bin as 6 bytes plus dimensions × element size: 1,536 float32 dimensions take 6,150 bytes, against about 13.8 KB for the same embedding as a List of doubles
- One element type and one dimension count per bin across every record, matching the query vectors aimed at that bin
- A new bin per embedding model, for example `emb_v2` beside `emb_v1` while re-embedding, then switching queries over and dropping the old bin
- Several vector bins on one record (for example a title and a body embedding), or one record per chunk keyed by document and chunk ID, when several embeddings belong to one entity
- Narrowing candidates with a secondary index or filter on another bin, sized per [query-secondary-index-discipline.md](aerospike-development-query-secondary-index-discipline.md), then ranking them by distance with [query-top-k-ranking.md](aerospike-development-query-top-k-ranking.md)

**Avoid**

- Storing a new embedding as a List of floats or as bytes on 8.2.1 and later; distance expressions cannot score either
- Append, prepend or increment on a vector bin; they fail with `AS_ERR_INCOMPATIBLE_TYPE` (12), so replace the whole vector
- A vector inside a List or Map at any depth, such as a map of embeddings keyed by chunk; the write fails with `AS_ERR_PARAMETER` (4) and the detail `list/map cannot hold a vector`
- Zero dimensions, more than 256 KiB of element data (65,536 float32 or 131,072 float16 dimensions), or NaN or infinite elements; the server rejects the write with `AS_ERR_PARAMETER` (4) and a detail starting `vector:`
- A secondary index on a vector bin, which never indexes a vector value, or an expression index that returns a vector, which the server refuses
- Writing back vector bytes left by Aerospike Vector Search without checking them; data that fails 8.2.1 validation stays readable, but distance expressions cannot use it and rewriting it fails, so operators run `asvalidation` 2.4.0 or later before upgrading, and its `--vector-fix` rewrites such data as blobs

**See also**

- [expr-vector-distance.md](aerospike-development-expr-vector-distance.md) (scoring a vector bin)
- [query-top-k-ranking.md](aerospike-development-query-top-k-ranking.md) (nearest-neighbor queries)
- [model-bin-cdt-multiple-records.md](aerospike-development-model-bin-cdt-multiple-records.md)
- [model-record-size-hardware-efficiency.md](aerospike-development-model-record-size-hardware-efficiency.md)
- [cdt-nesting-depth-limit.md](aerospike-development-cdt-nesting-depth-limit.md)
- [client-source-of-truth.md](aerospike-development-client-source-of-truth.md) (where the client's vector type is named)
- [Vector data type](https://aerospike.com/docs/develop/data-types/vector), [Vector distance expressions](https://aerospike.com/docs/develop/expressions/vector), [Top-K queries](https://aerospike.com/docs/develop/learn/queries/top-k)
