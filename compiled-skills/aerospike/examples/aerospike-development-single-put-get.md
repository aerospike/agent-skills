# Official doc examples: create (put) and read (get)

Related rules: [single-record-operations.md](../references/aerospike-development-single-record-operations.md), [policy-reuse-timeouts-retries.md](../references/aerospike-development-policy-reuse-timeouts-retries.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

Aerospike publishes **full runnable Create/Read samples** for each client. **Do not duplicate** those long listings here—use the links below. The **minimal Python SDK and Java SDK** snippets only show connect → put → get shape.

**Official guides (Create + Read — use each page's complete example or Code block for the full program):**

| Client | Create | Read |
|----------|--------|------|
| Java SDK, Python SDK | [Create](https://aerospike.com/docs/develop/client/sdk/usage/create#complete-example) | [Read](https://aerospike.com/docs/develop/client/sdk/usage/read#complete-example) |
| Go | [Create](https://aerospike.com/docs/develop/client/go/usage/atomic/create#code-block) | [Read](https://aerospike.com/docs/develop/client/go/usage/atomic/read#code-block) |
| Node.js | [Create](https://aerospike.com/docs/develop/client/node/usage/atomic/create#code-block) | [Read](https://aerospike.com/docs/develop/client/node/usage/atomic/read#code-block) |
| C# | [Create](https://aerospike.com/docs/develop/client/csharp/usage/atomic/create#code-block) | [Read](https://aerospike.com/docs/develop/client/csharp/usage/atomic/read#code-block) |
| Rust | [Create](https://aerospike.com/docs/develop/client/rust/usage/atomic/create) | [Read](https://aerospike.com/docs/develop/client/rust/usage/atomic/read) |
| Java (legacy) | [Create](https://aerospike.com/docs/develop/client/java/usage/atomic/create#code-block) | [Read](https://aerospike.com/docs/develop/client/java/usage/atomic/read#code-block) |
| Python (legacy) | [Create](https://aerospike.com/docs/develop/client/python/usage/atomic/create#code-block) | [Read](https://aerospike.com/docs/develop/client/python/usage/atomic/read#code-block) |

## Minimal examples

Full runnable samples live on each linked page.

### Python SDK

```python
from aerospike_sdk import Behavior, DataSet
from aerospike_sdk.sync import ClusterDefinition

with ClusterDefinition("127.0.0.1", 3000).connect() as cluster:
    session = cluster.create_session(Behavior.DEFAULT)
    key = DataSet.of("test", "demo").id("user-1")

    session.upsert(key).put({"name": "Ada", "score": 42}).execute()
    record = session.query(key).execute().first_or_raise().record_or_raise()
    print(record.bins)
```

### Java SDK

```java
import com.aerospike.client.sdk.Cluster;
import com.aerospike.client.sdk.ClusterDefinition;
import com.aerospike.client.sdk.DataSet;
import com.aerospike.client.sdk.Key;
import com.aerospike.client.sdk.Record;
import com.aerospike.client.sdk.Session;
import com.aerospike.client.sdk.policy.Behavior;

try (Cluster cluster = new ClusterDefinition("127.0.0.1", 3000).connect()) {
    Session session = cluster.createSession(Behavior.DEFAULT);
    Key key = DataSet.of("test", "demo").id("user-1");

    session.upsert(key).bin("name").setTo("Ada").bin("score").setTo(42).execute();
    Record record = session.query(key).execute().getFirstRecord();
    System.out.println(record.bins);
}
```

Import `Record` explicitly: a wildcard import of `com.aerospike.client.sdk.*` makes it ambiguous with `java.lang.Record`.

Hubs: [Developer SDK](https://aerospike.com/docs/develop/client/sdk/) · [Java (legacy)](https://aerospike.com/docs/develop/client/java) · [Python (legacy)](https://aerospike.com/docs/develop/client/python).
