# Reference pack (`aerospike-development`)

**Rules:** one concern per file; YAML frontmatter (`title`, `impact`, `tags`, `doc`). **`ex-*`:** link-first pointers to Aerospike docs (repository **CONTRIBUTING.md**, *Token footprint*). `_` prefix = templates. **`doc`:** [Aerospike Documentation](https://aerospike.com/docs/).

## Example walkthroughs

| File | Topic |
|------|--------|
| [cdt-list-append.md](../examples/cdt-list-append.md) | CDT list append (Java SDK) |
| [cdt-map-nested-vehicles.md](../examples/cdt-map-nested-vehicles.md) | Nested maps / vehicles (Java SDK + Python SDK) |
| [client-singleton.md](../examples/client-singleton.md) | Singleton cluster (Python SDK) |
| [policy-explicit-defaults.md](../examples/policy-explicit-defaults.md) | Defaults in a derived behavior (Python SDK) |
| [batch-read-by-keys.md](../examples/batch-read-by-keys.md) | Batch reads (conceptual) |
| [single-put-get.md](../examples/single-put-get.md) | Create/Read **links** + minimal Python SDK/Java SDK |
| [batch-official-links.md](../examples/batch-official-links.md) | Batch **links** + minimal Python SDK/Java SDK |
| [operate-mixed-read-write.md](../examples/operate-mixed-read-write.md) | `operate` mixed R/W (Java SDK) |
| [query-top-k-nearest-neighbor.md](../examples/query-top-k-nearest-neighbor.md) | Top-K nearest neighbors over a vector bin (Java SDK + Python SDK) |

TOC: [examples.md](../examples.md).

## Impact legend

| Level | Meaning |
|-------|---------|
| HIGH | Wrong pattern often causes outages, severe latency, or data races at scale |
| MEDIUM | Performance or correctness issues in common conditions |
| LOW | Style, clarity, or incremental tuning |

## By prefix

| Prefix | Topic |
|--------|--------|
| `client-` | Singleton client, pools, warmup, tend, error-rate backoff, direct node reachability |
| `policy-` | Policies: timeouts/retries, client defaults, replica & read modes, sendKey, commit level, generation/CAS, replace |
| `cdt-` | Lists/maps, nesting, bounded growth, server-side collection ops |
| `expr-` | Filter and operation expressions; compute-to-data; AEL text; vector distance |
| `query-` | Queries, secondary indexes, cardinality, index choices from access paths, SDK query optimizer, Top-K ranking |
| `batch-` | Batch reads/writes across keys; dedupe keys, `operate` per key |
| `operate-` | `operate`: record lock, mixed read/write, bin-level atomicity |
| `single-` | Single-record CRUD, TTL/void-time, NSUP/default-ttl, delete, durable deletes (EE) |
| `model-` | Keys, namespace/set boundaries, flat bins vs CDT vs multiple records, denormalization, access paths, record size vs index and disk, hot keys, client API choice, vector bins for embeddings, system limits |
| `sec-` | App-facing security (TLS, auth); not cluster ops |

## Rule files

### client-

- [client-source-of-truth.md](client-source-of-truth.md) — read the client repository's AI coding agent entry point before generating code for it
- [client-singleton.md](client-singleton.md)
- [client-pools-warmup.md](client-pools-warmup.md)
- [client-direct-node-access.md](client-direct-node-access.md)
- [client-error-rate-backoff.md](client-error-rate-backoff.md)

### policy-

- [policy-reuse-timeouts-retries.md](policy-reuse-timeouts-retries.md)
- [policy-client-defaults.md](policy-client-defaults.md)
- [policy-read-replica-consistency.md](policy-read-replica-consistency.md)
- [policy-send-key.md](policy-send-key.md)
- [policy-write-commit-level.md](policy-write-commit-level.md)
- [policy-generation-cas.md](policy-generation-cas.md)
- [policy-replace-whole-record.md](policy-replace-whole-record.md)

### single-

- [single-record-operations.md](single-record-operations.md)
- [single-ttl-expiration-retention.md](single-ttl-expiration-retention.md)
- [single-ttl-nsup-default-ttl.md](single-ttl-nsup-default-ttl.md)
- [single-delete-durable-deletes.md](single-delete-durable-deletes.md)

### model-

- [model-access-paths-denormalization.md](model-access-paths-denormalization.md)
- [model-namespace-set-boundaries.md](model-namespace-set-boundaries.md)
- [model-bin-cdt-multiple-records.md](model-bin-cdt-multiple-records.md)
- [model-client-api-choice.md](model-client-api-choice.md)
- [model-record-size-hardware-efficiency.md](model-record-size-hardware-efficiency.md)
- [model-hot-keys.md](model-hot-keys.md)
- [model-vector-bins.md](model-vector-bins.md)
- [model-system-limits.md](model-system-limits.md) — names, keys and indexed values against the system limits page; the limits the server does not enforce or that fail silently

### cdt-

- [cdt-bounded-collections.md](cdt-bounded-collections.md)
- [cdt-nested-collections.md](cdt-nested-collections.md)
- [cdt-nesting-depth-limit.md](cdt-nesting-depth-limit.md)
- [cdt-server-side-ops.md](cdt-server-side-ops.md)

### expr-

- [expr-compute-to-data.md](expr-compute-to-data.md)
- [expr-ael-text.md](expr-ael-text.md)
- [expr-vector-distance.md](expr-vector-distance.md)

### query-

- [query-optimizer-index-selection.md](query-optimizer-index-selection.md)
- [query-secondary-index-discipline.md](query-secondary-index-discipline.md)
- [query-sindex-by-access-path.md](query-sindex-by-access-path.md)
- [query-top-k-ranking.md](query-top-k-ranking.md)

### batch-

- [batch-parallel-key-operations.md](batch-parallel-key-operations.md)

### operate-

- [operate-record-lock-read-write.md](operate-record-lock-read-write.md)
- [operate-atomicity.md](operate-atomicity.md)

### sec-

- [sec-client-tls-auth.md](sec-client-tls-auth.md)
