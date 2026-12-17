---
title: Write AEL with matching literal types, presence checks and bound values
impact: HIGH
tags: expressions, ael, developer-sdk, filters, injection
doc: https://aerospike.com/docs/develop/client/sdk/concepts/ael/
also:
  - https://aerospike.com/docs/develop/client/sdk/concepts/ael/authoring-ael-expressions
  - https://aerospike.com/docs/develop/client/sdk/concepts/ael/debugging-ael-expressions
  - https://aerospike.com/docs/develop/client/sdk/concepts/ael/reference/type-inference-and-limits
last_verified: 2026-12-17
---

## Write AEL with matching literal types, presence checks and bound values

**Rule**

On Database 8.2.0 and later, when a client sends Aerospike Expression Language (AEL) text, write it so its literals match the bins' types, it guards against missing bins, and untrusted values reach it only through a prepared template that escapes them, because the server compiles the text on every request and a type mismatch or a missing bin drops records without an error.

**Why**

AEL is a text form of expressions, such as `$.age >= 21 and 'vip' in $.tags`. The Java SDK and Python SDK take it for filters and for read and write expressions. The Rust and Go clients take it only as a complete filter expression, which the server accepts only at the top level, so it cannot be nested inside builder expressions. Every client sends the text as-is: it is parsed and compiled only on the server, so nothing checks it before it leaves the client. A string that does not parse, or whose types conflict, fails the whole request with `AS_ERR_PARAMETER` (4); at error-detail verbosity 2 the message carries the line and column.

A string that compiles can still match nothing. AEL infers each bin's type from the literals and operators around it, so `$.price >= 10` treats `price` as an integer and finds no record whose `price` is a float. A filter treats a comparison on a missing bin as unknown, which counts as false, so those records drop out with no error.

The SDKs' `%s` and `%d` style arguments to a filter are plain string formatting: they neither quote nor escape, so a value containing a quote can end a string literal and change the expression. The SDKs' prepared templates quote and escape each bound value instead. The Rust and Go clients have no prepared template, so the application has to validate and escape values itself.

AEL text, its compiled form and the parser's nesting each have hard limits (1 MiB of source, 1 MiB compiled, a parser stack of 512), checked on every request. Only AEL sent through an SDK query drives index selection, per [query-optimizer-index-selection.md](aerospike-development-query-optimizer-index-selection.md); the other clients' AEL filter is evaluated per record like any filter expression.

**Prefer**

- Float literals with digits on both sides of the point, such as `10.0`, when comparing a float bin
- An explicit type suffix such as `:INT`, `:FLOAT`, `:LIST` or `:MAP` where the type cannot be inferred: cross-bin comparisons, numeric casts, `count()`, or a wildcard right after the bin name
- `exists()`, or a `when` with a default, on any bin a record may lack
- The SDK's prepared template, with placeholders that quote and escape each bound value, for every value that comes from outside the code; in the Rust and Go clients, validate and escape such values before building the text
- Error-detail verbosity 2 while authoring, to get the line and column of a parse error, per [policy-client-defaults.md](aerospike-development-policy-client-defaults.md)
- A size check on AEL assembled from a variable number of clauses before sending it
- Quotes around a map key that is a reserved word, such as `$.m.'type'`

**Avoid**

- `=` for equality, or a path without the leading `$.`
- Mixing an integer bin with a float literal in arithmetic, inside or outside `let`; the server rejects it, and a cross-bin mix it cannot catch excludes every record from a filter
- Inserting untrusted input into AEL by concatenation, interpolation or the `%s` and `%d` arguments
- Reading a filter that returns nothing as proof no record matches; check literal types and missing bins, and fail on filtered-out records (`AS_ERR_FILTERED_OUT`, 27) while debugging
- A vector distance in AEL; it has no distance function, so build that expression with the builder per [expr-vector-distance.md](aerospike-development-expr-vector-distance.md)

**See also**

- [query-optimizer-index-selection.md](aerospike-development-query-optimizer-index-selection.md) (how a query's AEL picks an index)
- [expr-compute-to-data.md](aerospike-development-expr-compute-to-data.md)
- [model-client-api-choice.md](aerospike-development-model-client-api-choice.md)
- [cdt-nesting-depth-limit.md](aerospike-development-cdt-nesting-depth-limit.md) (AEL List and Map literals)
- [AEL overview](https://aerospike.com/docs/develop/client/sdk/concepts/ael/), [Authoring AEL expressions](https://aerospike.com/docs/develop/client/sdk/concepts/ael/authoring-ael-expressions), [Debugging AEL expressions](https://aerospike.com/docs/develop/client/sdk/concepts/ael/debugging-ael-expressions)
