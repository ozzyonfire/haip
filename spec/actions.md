# Actions — draft

Actions are registered server capabilities with identifiers, typed inputs, authorization policies and deterministic handlers. Components reference action IDs rather than executable code.

```json
{"v":"0.1","type":"action.invoke","id":"request-1","session":"s1","payload":{"action":"home.setTemperature","args":{"target":22},"idempotencyKey":"op-1"}}
```

Validate identity, permissions, arguments and required confirmations server-side. Return correlated results; publish actual state separately. Prefer idempotent set operations to toggles. Deduplicate retries within documented scopes and reconcile uncertain external effects rather than assuming exactly-once execution.

Presentation-only operations can run locally. Domain mutations require authorized handlers. High-risk actions may require server-issued confirmation. Reasoning can invoke an agent; ordinary controls need not. Audit and rate-limit actions; validate agent-generated references against the registry.
