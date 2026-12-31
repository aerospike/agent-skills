---
title: Check names, keys and indexed values against the system limits page before finalizing a schema
impact: HIGH
tags: modeling, limits, naming, sindex, keys, schema-review
doc: https://aerospike.com/docs/database/reference/limitations/
also:
  - https://aerospike.com/docs/database/reference/config/#namespace__max-record-size
  - https://aerospike.com/docs/database/reference/logs/#sindex__1896135965
last_verified: 2026-12-30
---

## Check names, keys and indexed values against the system limits page before finalizing a schema

**Rule**

Check every set, bin, secondary index, user and role name, every primary key type, and every bin you will put a secondary index on against the [system limits](https://aerospike.com/docs/database/reference/limitations/) page before the schema is finalized, because the server rejects only some violations: it accepts names that later make a command act on another object, and some limits fail without any error. In the application, validate any name, key or indexed value that is built at run time, such as a set name made from a tenant ID, before the first client call that uses it. Namespace names are defined in the server configuration file, not through a client, so check them there.

**Why**

The limits fall into three groups, and only the last one produces an error the application sees.

*Not enforced.* Each kind of name has its own list of characters it can't contain, and neither the server nor the clients check it. A name that breaks its list can act on the wrong object, or do nothing and report success. `truncate` of the set `a;b` empties the set `a`. A secondary index on a set or bin with a pipe in its name is reported as created, but it isn't, and the same goes for a user or role with a pipe. [Characters in names](https://aerospike.com/docs/database/reference/limitations/#characters-in-names) says what each character does. Other characters are allowed, so a set named `orders.2026` is valid.

*Silent.* A string or blob value longer than the secondary index size limit is still written, but it is left out of the index, and the only sign is a WARNING in the server log. A query whose string or blob predicate is over the same limit fails with error 4 (`AEROSPIKE_ERR_REQUEST_INVALID`). String and blob indexes answer only equality today, so the only query that could find such a value is itself over the limit and fails; the missing entry cannot show up as a missed record yet. It will once string indexes answer range or other queries, so keep indexed values under the limit now. The generation counter also wraps, at a different value in AP and SC namespaces; see [policy-generation-cas.md](aerospike-development-policy-generation-cas.md).

*Enforced, but easy to misjudge.* Name limits are counted in bytes, not characters, so a name with multi-byte UTF-8 characters reaches the limit sooner than its length suggests. Several limits depend on the server version, the edition or the client: sets per namespace, bins per record, secondary indexes per namespace, records written by one transaction, and `max-record-size`. Primary keys can only be strings, integers or bytes. Current clients define no key size limit: the C-based clients never did, and the Java client from 8.0.0, like the Java SDK, sizes its buffers to fit the key. The page's figure of just under 8 KiB for Java comes from Java client 7.x and earlier, which used a fixed 8 KiB buffer. These values change between releases, which is why this rule points to the page instead of copying them; a copy goes out of date and nothing flags it.

**Prefer**

- Set and bin names without `:`, `;`, `,`, `|` or control characters such as tabs and line breaks
- Secondary index names without `:`, `;` or control characters
- User and role names without `|`
- Namespace names, in the server configuration file, without `:`, `;`, `|`, `/`, `}`, `#` or a space
- For names built at run time, one validation function in the application that checks the list for that kind of name, the reserved word `null` and the length in UTF-8 bytes, and returns an error instead of replacing characters, which can turn two names into one
- Measuring each name in UTF-8 bytes and reading the current maximum for it from the limits page
- Before indexing a string or blob bin, confirming its values stay under the page's secondary index size limit; the WARNING in the server log is the only sign that a value was left out of the index
- Primary keys that are strings, integers or bytes; only Java client 7.x and earlier stop a key at just under 8 KiB, so don't apply the page's Java figure to the Java client 8.0.0 or later or to the Java SDK
- Reading sets per namespace, bins per record, secondary indexes per namespace and records per transaction from the page whenever a design ties one of those counts to data volume
- Treating generation as a value that wraps, per [policy-generation-cas.md](aerospike-development-policy-generation-cas.md)

**Avoid**

- Quoting a limit from memory instead of reading it from the page
- Any name that is the reserved word `null`. The match is exact and case-sensitive: info output such as the secondary index list prints `null` for a missing set or bin, so a set or bin with that name can't be told apart from none. Names that only contain the letters, such as `annulled`, are fine
- Limiting names to letters, digits, `_`, `-` and `$`; the page has no such rule, and it rejects names that work
- Assuming that a name is valid, or that a value is in the secondary index, because the client call succeeded
- Counting characters instead of bytes when checking a name length
- A set, bin or secondary index per tenant, tag or day, which grows a capped count with the data; use a collection bin or more records instead, per [model-bin-cdt-multiple-records.md](aerospike-development-model-bin-cdt-multiple-records.md)

**See also**

- [Draw namespace and set boundaries for retention, security, and operations](aerospike-development-model-namespace-set-boundaries.md)
- [Keep List and Map nesting within 64 levels](aerospike-development-cdt-nesting-depth-limit.md)
- [Design secondary indexes for query paths—not for every column](aerospike-development-query-secondary-index-discipline.md)
- [Size records for primary-index overhead and disk bandwidth](aerospike-development-model-record-size-hardware-efficiency.md)
