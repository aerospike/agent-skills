# Example: Top-K nearest-neighbor query

Related rules: [query-top-k-ranking.md](../references/aerospike-development-query-top-k-ranking.md), [expr-vector-distance.md](../references/aerospike-development-expr-vector-distance.md), [model-vector-bins.md](../references/aerospike-development-model-vector-bins.md), [query-optimizer-index-selection.md](../references/aerospike-development-query-optimizer-index-selection.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official sources:** [Rank filtered records by vector similarity](https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query) (full program per client), [Top-K queries](https://aerospike.com/docs/develop/learn/queries/top-k), [Vector expressions](https://aerospike.com/docs/develop/expressions/vector)

**Scenario:** Return the ten products most similar to a query embedding, among in-stock products in one category, ranked on the server. Requires Database 8.2.1 or later on every node.

Each query narrows candidates with an AEL `where`, so the server can pick a secondary index; projects cosine similarity into a computed `similarity` bin; and ranks by it, descending, keeping the top 10.

## Java SDK

```java
import com.aerospike.client.sdk.DataSet;
import com.aerospike.client.sdk.Record;
import com.aerospike.client.sdk.RecordStream;
import com.aerospike.client.sdk.exp.Exp;
import com.aerospike.client.sdk.exp.VectorExp;
import com.aerospike.client.sdk.query.BinDataType;
import com.aerospike.client.sdk.query.Order;
import com.aerospike.client.sdk.vector.Vector;
import com.aerospike.client.sdk.vector.VectorDistanceMetric;

// session as in single-put-get.md; each product has name, category, stock and
// a float32 vector bin "embedding" written with Vector.ofFloat32(...)
DataSet products = DataSet.of("test", "products");
Vector query = Vector.ofFloat32(new float[] {0.10f, 0.95f, 0.40f, 0.08f});  // embedding model output

try (RecordStream rs = session.query(products)
        .where("$.category == 'electronics' and $.stock > 0")
        .bin("name").get()
        .bin("similarity").selectFrom(
            VectorExp.distance(VectorDistanceMetric.COSINE_SIMILARITY, query, Exp.vectorBin("embedding")))
        .orderBy("similarity", BinDataType.DOUBLE, Order.DESC)  // cosine: larger is closer
        .topK(10)
        .execute()) {
    while (rs.hasNext()) {
        Record rec = rs.next().recordOrThrow();
        System.out.printf("%s %.4f%n", rec.getString("name"), rec.getDouble("similarity"));
    }
}
```

## Python SDK

```python
from aerospike_sdk import BinDataType, DataSet, Exp, Order, Vector, VectorDistanceMetric

# session as in single-put-get.md; each product has sku, category, in_stock and
# a vector bin "embedding" written with Vector([...]) (float32 by default)
products = DataSet.of("test", "products")
probe = Vector([0.12, 0.88, 0.47])  # embedding model output

similarity = Exp.vector_distance(
    VectorDistanceMetric.COSINE_SIMILARITY, probe, Exp.vector_bin("embedding"),
)
stream = (
    session.query(products)
    .where("$.category == 'shoes' and $.in_stock == true")
    .bin("sku").get()
    .bin("similarity").select_from(similarity)
    .order_by("similarity", BinDataType.DOUBLE, Order.DESC)  # cosine: larger is closer
    .top_k(10)
    .execute()
)
for row in stream:
    bins = row.record_or_raise().bins
    print(bins["sku"], bins["similarity"])
```

**Why:** Each node ranks its own matches and sends only its best 10; the client merges them. The response carries a score per record, not the vectors.

**Gotchas:**

- The query vector must have the same element type and dimension count as the stored vectors; a record whose vector differs, or has none, drops out without an error. With eval-no-fail on the read (`ignoreEvalFailure()` in Java, `ignore_eval_failure=True` in Python), such records stay in and rank last, with no `similarity` bin.
- Rank `EUCLIDEAN_SQUARED` ascending; `DOT_PRODUCT` and `COSINE_SIMILARITY` descending.
- A node sends nothing until it has ranked every candidate, so on a large set raise the query socket timeout or set it to 0; a Top-K query stops at the total timeout with error 212 and no records. See [query-top-k-ranking.md](../references/aerospike-development-query-top-k-ranking.md).
- k runs from 1 to 1000, and a Top-K query takes no record limit or paging.
- Check the cluster first: `cluster.supportsTopK()` in Java, `cluster.supports_vector()` and `cluster.supports_query_top_k()` in Python.

**More:** [Rust, Go, Node.js and legacy client tabs](https://aerospike.com/docs/develop/tutorials/queries/hybrid-vector-query) in the tutorial
