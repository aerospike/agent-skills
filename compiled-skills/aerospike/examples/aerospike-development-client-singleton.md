# Example: Singleton cluster

Related rules: [client-singleton.md](../references/aerospike-development-client-singleton.md), [policy-reuse-timeouts-retries.md](../references/aerospike-development-policy-reuse-timeouts-retries.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official sources:** [Connect to Aerospike — Connection lifecycle](https://aerospike.com/docs/develop/client/sdk/connect#connection-lifecycle), [Connection management — Best practices](https://aerospike.com/docs/develop/client/sdk/concepts/connections#best-practices)

**Docs:** [Developer SDK](https://aerospike.com/docs/develop/client/sdk/), [Client architecture](https://aerospike.com/docs/database/learn/architecture/clients)

**Scenario:** One long-lived cluster connection per process; avoid connect/close per request.

Python SDK, synchronous API:

```python
import atexit

from aerospike_sdk import AerospikeError, Behavior, DataSet
from aerospike_sdk.sync import ClusterDefinition

# Connect once at startup, not per request, and outside a `with` block,
# because the cluster lives as long as the process.
cluster = ClusterDefinition("127.0.0.1", 3000).connect()
session = cluster.create_session(Behavior.DEFAULT)
atexit.register(cluster.close)  # or close it in the framework's shutdown hook

users = DataSet.of("test", "users")


def write_data(user_id, bins):
    try:
        session.upsert(users.id(user_id)).put(bins).execute()
    except AerospikeError as e:
        print(f"Write failed: {e}")
```

**Why:** The cluster holds the connection pools and tends the cluster map; reusing it avoids socket churn and repeated topology work. A session opens no connections, so sessions with different behaviors are cheap to create from the one cluster.

**Legacy clients:** code already on a legacy client keeps one client object per process the same way: [Java (legacy)](https://aerospike.com/docs/develop/client/java) · [Python (legacy)](https://aerospike.com/docs/develop/client/python).

**Other languages:** [Go](https://aerospike.com/docs/develop/client/go) · [Node.js](https://aerospike.com/docs/develop/client/node) · [C#](https://aerospike.com/docs/develop/client/csharp)
