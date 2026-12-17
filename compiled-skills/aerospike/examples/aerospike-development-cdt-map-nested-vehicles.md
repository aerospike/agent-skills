# Example: Nested list of maps — insert a vehicle at index 0

Related rules: [cdt-nested-collections.md](../references/aerospike-development-cdt-nested-collections.md), [cdt-server-side-ops.md](../references/aerospike-development-cdt-server-side-ops.md), [cdt-bounded-collections.md](../references/aerospike-development-cdt-bounded-collections.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official source:** [Working with nested collection data types — Add a new vehicle as the default](https://aerospike.com/docs/develop/expressions/nesting#add-a-new-vehicle-as-the-default) (Java SDK and Python SDK tabs)

The doc models a `vehicles` bin as a **list of maps** (each map is a vehicle). This sample inserts a new map at index `0` of an unordered list with the unique and no-fail options (`ADD_UNIQUE | NO_FAIL`), so a duplicate is skipped without failing the call, and reads the list back in the same command. See the nesting guide for **K-ordered** maps, which are recommended for performance and which servers below 8.2.0 need for `ADD_UNIQUE` comparison.

## Java SDK

```java
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import com.aerospike.client.sdk.Record;

// session and key as in single-put-get.md

Map<String, Object> vehicle = new TreeMap<>();  // stored as a K-ordered map
vehicle.put("color", "red");
vehicle.put("license", "5DEF456");
vehicle.put("make", "Ford");
vehicle.put("model", "Mustang");

Record record = session.upsert(key)
    .bin("vehicles").listInsert(0, vehicle, opts -> opts.addUnique().allowFailures())
    .bin("vehicles").get()
    .execute()
    .getFirstRecord();
List<?> vehicles = record.operationResult(1).getList();
```

## Python SDK

```python
from aerospike_sdk import SortedMap

vehicle = SortedMap({  # stored as a K-ordered map
    "color": "red",
    "license": "5DEF456",
    "make": "Ford",
    "model": "Mustang",
})

result = (
    session.upsert(key)
    .bin("vehicles").list_insert(0, vehicle, unique=True, no_fail=True)
    .bin("vehicles").get()
    .execute()
    .first_or_raise()
)
vehicles = result.operation_result(1)
```

**Why:** Server-side `operate` updates the nested structure atomically; `TreeMap` and `SortedMap` build the **K-ordered** map form, which is recommended for performance and, below 8.2.0, needed for reliable map equality checks. The insert and the read both target `vehicles`, so read the list by operation index rather than by bin name.

**More:** [Map operation cards](https://aerospike.com/docs/develop/data-types/collections/map/operations/) (every map operation with args, return, and a code tab per client) · [Context (CDT paths)](https://aerospike.com/docs/develop/data-types/collections/context/) · [Path expressions](https://aerospike.com/docs/develop/expressions/path/) · [Other language tabs](https://aerospike.com/docs/develop/expressions/nesting#add-a-new-vehicle-as-the-default) on the same page, including the legacy clients
