# Example: `operate` with mixed read and write

Related rules: [operate-record-lock-read-write.md](../references/aerospike-development-operate-record-lock-read-write.md), [operate-atomicity.md](../references/aerospike-development-operate-atomicity.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official source:** [Bin operations — Code example of the operate command](https://aerospike.com/docs/develop/learn/bin-operations/#code-example-of-the-operate-command)

**Scenario:** Increment a counter, append to a string, then **read back** the updated bins in **one** `operate` call (same record lock, one round trip).

Java SDK:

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
    Key key = DataSet.of("test", "demo").id("op-example");

    session.upsert(key)
        .bin("name").setTo("J. Smith")
        .bin("visits").setTo(1)
        .execute();

    // One operate command; each operation's result is read by its position.
    Record record = session.update(key)
        .bin("visits").add(1)         // op 0, write
        .bin("name").append(" Jr.")   // op 1, write
        .bin("visits").get()          // op 2
        .bin("name").get()            // op 3
        .execute()
        .getFirstRecord();

    System.out.format("visits: %d%n", record.operationResult(2).getLong());
    System.out.format("name: %s%n", record.operationResult(3).getString());
}
```

**Why:** The chained operations go to the server as one `operate` command and run in order, so the reads return the post-update values without a second network call.

**Gotcha:** A bin with both a write and a read in one command comes back as a list of per-operation results, so `record.getLong("visits")` fails; read each value by its operation index, as above. Do not combine bin-level updates with a **whole-record** read in the same `operate`; read each bin explicitly.

**More:** [Execution trace](https://aerospike.com/docs/develop/learn/bin-operations/#how-operate-executes) (mixed five-op walkthrough) · [Python SDK and other language tabs](https://aerospike.com/docs/develop/learn/bin-operations/#code-example-of-the-operate-command) on the same page
