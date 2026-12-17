# Aerospike SDK examples

Companion to the getting started skill ([SKILL.md](SKILL.md)). Copy and adapt namespace, set name, and key/bin names for the user's domain. For connection host in Docker Compose, use the service name (e.g. `aerospike`) instead of `127.0.0.1`.

## Python

Python SDK (`pip install aerospike-sdk`, Python 3.11+), preferred over the legacy `aerospike` package for full API access and better performance. This uses the SDK's synchronous API; the same chain works with `await` after importing `ClusterDefinition` from `aerospike_sdk` and connecting with `async with`.

```python
from aerospike_sdk import AerospikeError, Behavior, DataSet
from aerospike_sdk.sync import ClusterDefinition


def main():
    with ClusterDefinition("127.0.0.1", 3000).connect() as cluster:
        session = cluster.create_session(Behavior.DEFAULT)
        demo = DataSet.of("test", "demo")
        key = demo.id("user:1")

        try:
            session.upsert(key).put({"name": "Alice", "age": 30}).execute()
            print("Write OK")

            record = session.query(key).execute().first_or_raise().record_or_raise()
            print(f"Read OK: {record.bins}")
        except AerospikeError as e:
            print(f"Error: {e}")


main()
```

## Node.js

```javascript
const Aerospike = require("aerospike");

async function main() {
  const client = await Aerospike.connect({ hosts: "127.0.0.1:3000" });

  const namespace = "test";
  const set = "demo";

  const key = new Aerospike.Key(namespace, set, "user:1");
  const bins = { name: "Alice", age: 30 };
  const writePolicy = new Aerospike.WritePolicy({ totalTimeout: 5000 });

  try {
    await client.put(key, bins, {}, writePolicy);
    console.log("Write OK");

    const readPolicy = new Aerospike.ReadPolicy({ totalTimeout: 5000 });
    const record = await client.get(key, readPolicy);
    console.log("Read OK:", record.bins);
  } catch (err) {
    console.error("Error:", err);
  } finally {
    client.close();
  }
}

main();
```

## Go

The import path includes the major version per Go module semantics (currently `v8`). Check [the repo](https://github.com/aerospike/aerospike-client-go) for the latest major version tag and update the import path accordingly.

```go
package main

import (
	"log"
	"time"

	aero "github.com/aerospike/aerospike-client-go/v8"
)

func main() {
	client, err := aero.NewClient("127.0.0.1", 3000)
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	namespace := "test"
	set := "demo"

	wp := aero.NewWritePolicy(0, 0)
	wp.TotalTimeout = 5000 * time.Millisecond

	key, err := aero.NewKey(namespace, set, "user:1")
	if err != nil {
		log.Fatal(err)
	}

	bins := aero.BinMap{"name": "Alice", "age": 30}
	err = client.Put(wp, key, bins)
	if err != nil {
		log.Fatal(err)
	}
	log.Println("Write OK")

	rp := aero.NewPolicy()
	rp.TotalTimeout = 5000 * time.Millisecond

	record, err := client.Get(rp, key)
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("Read OK: %v", record.Bins)
}
```

## Java

Java SDK (Java 21+), preferred over the legacy Java client for full API access and better performance. Maven dependency — check [Maven Central](https://central.sonatype.com/artifact/com.aerospike/aerospike-client-sdk) for the latest version:

```xml
<dependency>
    <groupId>com.aerospike</groupId>
    <artifactId>aerospike-client-sdk</artifactId>
    <version>X.Y.Z</version> <!-- Replace with actual latest version from Maven Central -->
</dependency>
```

Import `Record` explicitly: a wildcard import of `com.aerospike.client.sdk.*` makes `Record` ambiguous with `java.lang.Record`, and `Behavior` lives in `com.aerospike.client.sdk.policy`.

```java
import com.aerospike.client.sdk.AerospikeException;
import com.aerospike.client.sdk.Cluster;
import com.aerospike.client.sdk.ClusterDefinition;
import com.aerospike.client.sdk.DataSet;
import com.aerospike.client.sdk.Record;
import com.aerospike.client.sdk.Session;
import com.aerospike.client.sdk.policy.Behavior;

public class AerospikeDemo {
    public static void main(String[] args) {
        try (Cluster cluster = new ClusterDefinition("127.0.0.1", 3000).connect()) {
            Session session = cluster.createSession(Behavior.DEFAULT);
            DataSet demo = DataSet.of("test", "demo");

            session.upsert(demo.id("user:1"))
                .bin("name").setTo("Alice")
                .bin("age").setTo(30)
                .execute();
            System.out.println("Write OK");

            Record record = session.query(demo.id("user:1"))
                .execute()
                .getFirstRecord();
            System.out.println("Read OK: " + record.bins);
        } catch (AerospikeException e) {
            e.printStackTrace();
        }
    }
}
```

## C#

Top-level statements are shown below; wrap in `Main` if the project uses explicit entry points.

```csharp
using Aerospike.Client;

var client = new AerospikeClient("127.0.0.1", 3000);

var ns = "test";
var set = "demo";

var writePolicy = new WritePolicy { totalTimeout = 5000 };
var key = new Key(ns, set, "user:1");

try
{
    client.Put(writePolicy, key, new Bin("name", "Alice"), new Bin("age", 30));
    Console.WriteLine("Write OK");

    var readPolicy = new Policy { totalTimeout = 5000 };
    var record = client.Get(readPolicy, key);
    Console.WriteLine($"Read OK: name={record.GetString("name")}, age={record.GetInt("age")}");
}
catch (AerospikeException e)
{
    Console.WriteLine($"Error: {e.Message}");
}
finally
{
    client.Close();
}
```

## Bulk writes and connection limits (Node.js)

The connection tuning guide describes `maxConnsPerNode` as the ceiling limit for the total number of connections allowed per client, per node. It also notes that connections used include primary commands as well as parallel sub-commands from batch and query. For large parallel write workloads in Node.js, either batch writes in smaller chunks or raise `maxConnsPerNode` when the workload legitimately needs more concurrency.

**Solution A:** batch writes in smaller chunks so each wave stays below the connection limit.

```javascript
const BATCH_SIZE = 50;

for (let i = 0; i < records.length; i += BATCH_SIZE) {
  const batch = records.slice(i, i + BATCH_SIZE);

  const results = await Promise.allSettled(
    batch.map((record) => {
      const key = new Aerospike.Key(namespace, set, record.id);
      return client.put(key, record.bins);
    })
  );

  const failures = results.filter((result) => result.status === "rejected");
  if (failures.length > 0) {
    console.error("Batch write failures:", failures);
  }
}
```

**Solution B:** raise the client connection cap when the workload legitimately needs more concurrency.

```javascript
const client = await Aerospike.connect({
  hosts: "127.0.0.1:3000",
  maxConnsPerNode: 300,
});
```

This connection-limit behavior can surface in any async SDK, but Node.js users hit it most often because large `Promise.all(...)` batches are common.
