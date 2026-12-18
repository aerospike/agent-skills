# Official doc examples: batch reads

Related rules: [batch-parallel-key-operations.md](../references/aerospike-development-batch-parallel-key-operations.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Concept:** [Batched commands](https://aerospike.com/docs/develop/learn/batch). Full samples with policies and per-key results live on each client's batch page—use the linked page, not a copy here.

**Official batch read guides:**

| Client | Batched commands (read + full example) |
|----------|----------------------------------------|
| Java SDK, Python SDK | [Batch operations](https://aerospike.com/docs/develop/client/sdk/usage/batch#batch-read) · [Handle partial failures](https://aerospike.com/docs/develop/client/sdk/usage/batch#handle-partial-failures) |
| Go | [Batch](https://aerospike.com/docs/develop/client/go/usage/multi/batch#code-block) |
| Node.js | [Batch](https://aerospike.com/docs/develop/client/node/usage/multi/batch) |
| C# | [Batch](https://aerospike.com/docs/develop/client/csharp/usage/multi/batch) |
| Rust | [Rust client hub](https://aerospike.com/docs/develop/client/rust) — batch APIs per crate version |
| Java (legacy) | [Batch](https://aerospike.com/docs/develop/client/java/usage/multi/batch#code-block) |
| Python (legacy) | [Batch](https://aerospike.com/docs/develop/client/python/usage/multi/batch#code-block) |

## Minimal examples

The SDKs leave keys with no record out of a batch read's results unless the query asks to include missing keys; then each such key comes back with `KEY_NOT_FOUND_ERROR`. Check every result's code, because a batch can succeed while some keys fail.

### Python SDK

```python
from aerospike_sdk import Behavior, DataSet, ResultCode
from aerospike_sdk.sync import ClusterDefinition

with ClusterDefinition("127.0.0.1", 3000).connect() as cluster:
    session = cluster.create_session(Behavior.DEFAULT)
    ufo = DataSet.of("sandbox", "ufodata")

    stream = session.query(ufo.ids(list(range(1, 11)))).include_missing_keys().execute()
    for row in stream:
        if row.is_ok:
            print(row.record.bins)
        elif row.result_code == ResultCode.KEY_NOT_FOUND_ERROR:
            print(row.key.value, "not found")
        else:
            print(row.key.value, row.to_exception())
```

### Java SDK

```java
import com.aerospike.client.sdk.Cluster;
import com.aerospike.client.sdk.ClusterDefinition;
import com.aerospike.client.sdk.DataSet;
import com.aerospike.client.sdk.RecordResult;
import com.aerospike.client.sdk.RecordStream;
import com.aerospike.client.sdk.ResultCode;
import com.aerospike.client.sdk.Session;
import com.aerospike.client.sdk.policy.Behavior;

try (Cluster cluster = new ClusterDefinition("127.0.0.1", 3000).connect()) {
    Session session = cluster.createSession(Behavior.DEFAULT);
    DataSet ufo = DataSet.of("sandbox", "ufodata");

    // RecordStream is an Iterator, not an Iterable, so loop with hasNext().
    try (RecordStream rs = session.query(ufo.ids(1, 2, 3, 4, 5, 6, 7, 8, 9, 10))
            .includeMissingKeys()
            .execute()) {
        while (rs.hasNext()) {
            RecordResult r = rs.next();
            if (r.isOk()) {
                System.out.println(r.getRecord().bins);
            } else if (r.getResultCode() == ResultCode.KEY_NOT_FOUND_ERROR) {
                System.out.println(r.getKey() + " not found");
            } else {
                System.out.println(r.getKey() + ": " + ResultCode.getResultString(r.getResultCode()));
            }
        }
    }
}
```
