# Protocol — draft 0.1

Initial wire encoding: UTF-8 JSON. Initial transport: WebSocket. Transport bindings are separate from protocol semantics.

```json
{"v":"0.1","type":"surface.snapshot","id":"m1","session":"s1","payload":{}}
```

Messages have unique IDs, typed payloads and optional session identifiers. Replies reference request IDs with replyTo. Errors contain machine-readable codes.

## Lifecycle
1. Connect and authenticate.
2. Client sends hello with supported versions, primitive profiles, extensions, inputs and resource limits.
3. Server sends welcome with negotiated capabilities, session and manifest.
4. Client subscribes to authorized surfaces; server sends snapshots then ordered updates.
5. Client invokes actions or submits agent input.
6. Reconnect using last applied revisions; replay or resnapshot.

Message families: hello/welcome, manifest.get/result, surface.subscribe/unsubscribe/snapshot/patch/remove, state.snapshot/patch, action.invoke/result, agent.input/output, error.

Unknown required features fail explicitly. Configured endpoints precede federated discovery. Validate complete declarations before publishing; partial LLM output is never executable. Authentication and authorization are mandatory outside explicit local development.
