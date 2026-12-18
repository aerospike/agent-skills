---
title: Keep List and Map nesting within 64 levels
impact: HIGH
tags: cdt, nesting, depth-limit, upgrade, xdr
doc: https://aerospike.com/docs/develop/data-types/collections/#nesting-depth-limit
also:
  - https://aerospike.com/docs/database/advanced/special-upgrades/820-upgrade#cdt-nesting-depth-limit
  - https://aerospike.com/docs/database/release/8-2-0#cdt-nesting-depth-limited-to-64-levels
  - https://aerospike.com/docs/database/release/8-2-1#list-and-map-nesting-limit
last_verified: 2026-12-17
---

## Keep List and Map nesting within 64 levels

**Rule**

On Database 8.2.0 and later, keep every List and Map bin within 64 levels of nesting, counting the bin's top-level collection as level 1 and every List or Map below it, empty ones included, because the server rejects a deeper value in any request and, from 8.2.1, any write that would leave the bin deeper. Values already stored deeper than 64 levels stay readable, but any request that sends one back is rejected, including a read-modify-write, an XDR shipment to a destination running 8.2.0 or later, and a restore of an older backup.

**Why**

Depth grows quietly: recursive trees and JSON-derived documents work until the first write after the upgrade, then fail on records that were valid before. The server checks depth when a value arrives, not when it is stored, and it does not scan stored data, so existing deep values stay hidden until something re-sends them. The check covers whole-bin writes, CDT operation values and context paths, and expression literals; `selectByPath` and `modifyByPath` also refuse a context deeper than 64.

Database 8.2.1 tightens the count. Database 8.2.0 checks an operation's value and its context path separately, so an operation that places a shallow value deep inside a bin can leave the bin past 64 levels; 8.2.1 counts from the bin's top level, including the levels above where the value lands. Database 8.2.0 also skips empty Lists and Maps without ordering flags, so an empty collection at level 65 passes 8.2.0 and fails on 8.2.1. Scalar writes into a List or Map already deeper than 64 levels are unaffected.

The failure carries no subcode. A whole-bin write returns `AS_ERR_UNKNOWN` (1), and a CDT operation or an expression literal returns `AS_ERR_PARAMETER` (4). On 8.2.1 a CDT operation, a context path that creates levels, `modifyByPath` or an expression write that would leave the bin too deep also returns 4, with a detail naming the operation such as `list_append: list/map nested too deeply`, and leaves the bin unchanged. The text `list/map nested too deeply` reaches the client only at error-detail verbosity 2 or higher. When XDR ships such a record to an 8.2.0 or later destination the source abandons it rather than retrying. Some clients also enforce the limit themselves.

Most models stay within 2 to 4 levels. A node that holds a collection of its children spends two levels per tree level, so a recursive tree reaches the cap at roughly 30 tree levels, not 64. Depth also adds record size and operation cost, so a shallow model is the better design regardless of the cap.

**Prefer**

- Shallow models; when nesting grows, flatten it or split it across records per [model-bin-cdt-multiple-records.md](aerospike-development-model-bin-cdt-multiple-records.md)
- An adjacency map keyed by node ID, one record per node, or one record per subtree for tree-shaped data
- Counting depth from the bin's top level in the application, including the levels above where a value lands, before writing caller-supplied or JSON-derived values
- Flattening existing values deeper than 64 levels at the source before upgrading the cluster or an XDR destination; the server will not find them for you

**Avoid**

- Storing a recursive tree or an arbitrary JSON document as one nested value
- CDT context paths deeper than 64 levels, including ones that create levels with `MAP_KEY_CREATE` or `LIST_INDEX_CREATE`
- Relying on `POLICY_NO_FAIL` in an expression write that can deepen a bin; on 8.2.1 a write that would go past 64 levels leaves the bin unchanged and returns no error
- AEL List or Map literals deeper than 64 levels; on 8.2.1 an XDR filter holding one fails to compile, so the node ships without the filter and records it excluded reach the destination, and an expression index holding one is not created
- A vector inside a List or Map at any depth, which the server refuses whatever the depth; see [model-vector-bins.md](aerospike-development-model-vector-bins.md)

**See also**

- [cdt-nested-collections.md](aerospike-development-cdt-nested-collections.md)
- [cdt-bounded-collections.md](aerospike-development-cdt-bounded-collections.md)
- [model-bin-cdt-multiple-records.md](aerospike-development-model-bin-cdt-multiple-records.md)
- [model-access-paths-denormalization.md](aerospike-development-model-access-paths-denormalization.md)
- [model-vector-bins.md](aerospike-development-model-vector-bins.md)
