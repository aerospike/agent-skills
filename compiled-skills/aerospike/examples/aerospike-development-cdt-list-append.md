# Example: CDT list append

Related rules: [cdt-server-side-ops.md](../references/aerospike-development-cdt-server-side-ops.md), [cdt-bounded-collections.md](../references/aerospike-development-cdt-bounded-collections.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official sources:** [`append` operation card](https://aerospike.com/docs/develop/data-types/collections/list/operations/#append) (args, return value, and a code tab per client), [List data type](https://aerospike.com/docs/develop/data-types/collections/list), [Update records](https://aerospike.com/docs/develop/client/sdk/usage/update) (Developer SDK, including list and map bins).

**Scenario:** Append one item to a per-user click history without read-modify-write.

Java SDK:

```java
import com.aerospike.client.sdk.DataSet;
import com.aerospike.client.sdk.Session;

public class ClickHistory {
    private static final DataSet USERS = DataSet.of("test", "users");

    public static void addClickHistory(Session session, String userId, String clickedItem) {
        session.upsert(USERS.id(userId))
            .bin("click_history").listAppend(clickedItem)
            .execute();
    }
}
```

**Why:** The append runs on the server as one list operation in one round trip, with no read-modify-write. The default behavior does not retry it, because a resent append would apply twice.

**Other languages:** [Python SDK](https://aerospike.com/docs/develop/client/sdk/) · [Go](https://aerospike.com/docs/develop/client/go) · [Node.js](https://aerospike.com/docs/develop/client/node) · [C#](https://aerospike.com/docs/develop/client/csharp) · [Java (legacy)](https://aerospike.com/docs/develop/client/java) · [Python (legacy)](https://aerospike.com/docs/develop/client/python)
