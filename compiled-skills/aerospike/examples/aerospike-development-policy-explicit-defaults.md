# Example: Explicit defaults in a derived behavior

Related rules: [policy-reuse-timeouts-retries.md](../references/aerospike-development-policy-reuse-timeouts-retries.md)

**All languages.** The linked documentation page carries this in tabbed examples, in the canonical tab order: **Java SDK, Python SDK, Rust, C#, Go, Node.js, C, Java (legacy), Python (legacy)**. Java, Python and C are on essentially every page, with Go, C# and Node.js close behind; **Java SDK, Python SDK and Rust are still rolling out** and are present on a minority of pages today. The snippets below are one or two languages for orientation — the documentation is the complete set, and the client's own repository is authoritative for its API surface ([client-source-of-truth.md](../references/aerospike-development-client-source-of-truth.md)).

**Official sources:** [Behaviors — Custom behaviors](https://aerospike.com/docs/develop/client/sdk/concepts/behaviors#custom-behaviors), [Policies](https://aerospike.com/docs/database/learn/policies/)

**Docs:** [Developer SDK](https://aerospike.com/docs/develop/client/sdk/)

**Scenario:** Set timeouts and retries once, in a behavior the sessions use, instead of per call.

Python SDK:

```python
from datetime import timedelta

from aerospike_sdk import Behavior
from aerospike_sdk.policy import Settings

app_defaults = Behavior.DEFAULT.derive_with_changes(
    "app-defaults",
    reads_point=Settings(
        total_timeout=timedelta(seconds=1),
        socket_timeout=timedelta(milliseconds=500),
        max_retries=2,
    ),
    writes_point=Settings(
        total_timeout=timedelta(seconds=1),
        socket_timeout=timedelta(milliseconds=500),
        retry_delay=timedelta(milliseconds=10),
    ),
    # Retry only writes that are safe to repeat; add, append and
    # collection writes keep the default single attempt.
    writes_retryable=Settings(max_retries=2),
)

session = cluster.create_session(app_defaults)  # cluster as in client-singleton.md
```

`reads_point` and `writes_point` cover single-record commands and leave batches and queries at their defaults; queries have no total timeout by default. A derived behavior's settings replace the parent's for the scopes they name, and within one behavior the per-shape settings apply after the retryability ones, so `max_retries` sits on `writes_retryable` rather than `writes_point`. Tune values for your SLA and network; treat defaults as a starting point, not universal constants.

**Why:** Centralizing defaults in a behavior keeps hot paths free of per-call policy objects and makes timeout and retry behavior auditable.

**Legacy clients:** set the same defaults in the client's policy configuration: [Java (legacy)](https://aerospike.com/docs/develop/client/java) · [Python (legacy)](https://aerospike.com/docs/develop/client/python).
