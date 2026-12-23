---
title: Check names, keys and indexed values against the system limits page before finalizing a schema
impact: HIGH
tags: modeling, limits, naming, sindex, keys, schema-review
doc: https://aerospike.com/docs/database/reference/limitations/
also:
  - https://aerospike.com/docs/database/reference/config/#namespace__max-record-size
  - https://aerospike.com/docs/database/reference/logs/#sindex__1896135965
last_verified: 2026-12-23
---

## Check names, keys and indexed values against the system limits page before finalizing a schema

**Rule**

Check every namespace, set, bin and secondary index name, every primary key type, and every bin you will put a secondary index on against the [system limits](https://aerospike.com/docs/database/reference/limitations/) page before the schema is finalized, because the server rejects only some violations: others are conventions it never checks, and some fail without any error.

**Why**

The limits fall into three groups, and only the last one produces an error the application sees.

*Not enforced.* Bin, set, namespace, secondary index, user and role names should use only `a-z`, `A-Z`, `0-9`, `_`, `-` and `$`, and none should be `null`. The server does not check this, so a name outside that set is accepted, and some features and tools then break on it, long after the data is written.

*Silent.* A string or blob value longer than the secondary index size limit is still written, but it is left out of the index, and the only sign is a WARNING in the server log. A query on that index then misses the record and returns no error. A query whose string or blob predicate is over the same limit fails with error 4 (`AEROSPIKE_ERR_REQUEST_INVALID`). The generation counter also wraps, at a different value in AP and SC namespaces; see [policy-generation-cas.md](aerospike-development-policy-generation-cas.md).

*Enforced, but easy to misjudge.* Name limits are counted in bytes, not characters, so a name with multi-byte UTF-8 characters reaches the limit sooner than its length suggests. Several limits depend on the server version, the edition or the client: sets per namespace, bins per record, secondary indexes per namespace, records written by one transaction, and `max-record-size`. Primary keys can only be strings, integers or bytes, and the largest key the Java client accepts is smaller than what the C-based clients accept. These values change between releases, which is why this rule points to the page instead of copying them; a copy goes out of date and nothing flags it.

**Prefer**

- Names that use only `a-z`, `A-Z`, `0-9`, `_`, `-` and `$`, and no name `null`, for bins, sets, namespaces, secondary indexes, users and roles
- Measuring each name in UTF-8 bytes and reading the current maximum for it from the limits page
- Before indexing a string or blob bin, confirming its values stay under the page's secondary index size limit, and checking the server log for the WARNING when an index query misses records that were written successfully
- Primary keys that are strings, integers or bytes, sized for the smallest key limit among the clients that will read them
- Reading sets per namespace, bins per record, secondary indexes per namespace and records per transaction from the page whenever a design ties one of those counts to data volume
- Treating generation as a value that wraps, per [policy-generation-cas.md](aerospike-development-policy-generation-cas.md)

**Avoid**

- Quoting a limit from memory instead of reading it from the page
- Assuming the server rejected an invalid name or an oversized indexed value because the write succeeded
- Counting characters instead of bytes when checking a name length
- A set, bin or secondary index per tenant, tag or day, which grows a capped count with the data; use a collection bin or more records instead, per [model-bin-cdt-multiple-records.md](aerospike-development-model-bin-cdt-multiple-records.md)

**See also**

- [Draw namespace and set boundaries for retention, security, and operations](aerospike-development-model-namespace-set-boundaries.md)
- [Keep List and Map nesting within 64 levels](aerospike-development-cdt-nesting-depth-limit.md)
- [Design secondary indexes for query paths—not for every column](aerospike-development-query-secondary-index-discipline.md)
- [Size records for primary-index overhead and disk bandwidth](aerospike-development-model-record-size-hardware-efficiency.md)
