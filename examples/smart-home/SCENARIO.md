# Smart home reference scenario

This is an illustrative proposed v0.1 message trace, not a finalized schema. Use simulated devices first. The agent exposes the same surface and action semantics to a web client with a native thermostat renderer and a terminal client with only baseline primitives. No live Home Assistant credentials are needed.

## 1. Connect
Both clients authenticate through the transport (mechanism TBD). Web sends:
```json
{"v":"0.1","type":"hello","id":"w1","payload":{"versions":["0.1"],"profiles":["baseline"],"extensions":{"home.thermostat":["1"]},"inputs":["pointer","keyboard"]}}
```
Terminal sends the same version/profile with extensions {} and inputs ["keyboard"]. Server replies to web:
```json
{"v":"0.1","type":"welcome","id":"s1","replyTo":"w1","session":"web-session","payload":{"version":"0.1","profile":"baseline","manifest":{"agent":"smart-home","surfaces":["home"],"required":["group","value","range"],"extensions":{"home.thermostat":["1"]}}}}
```
Terminal receives its own session. The server does not choose visual layouts based on device identity.

## 2. Subscribe and render
Each authorized session sends a subscription (web example):
```json
{"v":"0.1","type":"surface.subscribe","id":"w2","session":"web-session","payload":{"surface":"home"}}
```
The server sends a semantic surface to each subscriber, with session envelopes appropriate to each. Example:
```json
{"v":"0.1","type":"surface.snapshot","id":"s2","session":"web-session","payload":{"stream":"surface:home","revision":1,"document":{"id":"home","type":"group","label":"Home","children":[{"id":"thermostat","type":"home.thermostat","version":"1","props":{"current":{"bind":"/temperature/current"},"target":{"bind":"/temperature/target"},"action":"home.setTemperature","min":15,"max":30,"step":0.5,"unit":"Cel"},"fallback":{"id":"basic","type":"group","children":[{"id":"current","type":"value","label":"Indoor temperature","bind":"/temperature/current","unit":"Cel"},{"id":"target","type":"range","label":"Target","bind":"/temperature/target","min":15,"max":30,"step":0.5,"action":"home.setTemperature","argument":"target"}]}}]}}}
```
State follows independently:
```json
{"v":"0.1","type":"state.snapshot","id":"s3","session":"web-session","payload":{"stream":"state:home","revision":1,"document":{"temperature":{"current":21.5,"target":22}}}}
```
Binding paths resolve against the authorized home state document (association and argument mapping are provisional schema decisions). Until state arrives, render a pending state rather than invented values. Web renders a native thermostat; terminal renders a measurement and keyboard-operated numeric input. Both have the same semantics and constraints.

## 3. Execute a deterministic action
The terminal user selects 23 degrees:
```json
{"v":"0.1","type":"action.invoke","id":"t3","session":"terminal-session","payload":{"action":"home.setTemperature","args":{"target":23},"idempotencyKey":"op-1"}}
```
Server checks permission, action existence, typed arguments, range and step. The simulator sets its target and emits confirmed state. No model call occurs.
```json
{"v":"0.1","type":"action.result","id":"s4","replyTo":"t3","session":"terminal-session","payload":{"status":"success"}}
```
Both subscribed clients receive the following logical update (web envelope shown):
```json
{"v":"0.1","type":"state.patch","id":"s5","session":"web-session","payload":{"stream":"state:home","baseRevision":1,"revision":2,"patch":[{"op":"replace","path":"/temperature/target","value":23}]}}
```
Both display 23. The actual measured temperature remains 21.5. Result and state arrival order is not guaranteed across streams; do not infer device truth from action success. Retrying the same authorized logical invocation must not repeat a completed operation within its deduplication window.

## 4. Reconnect
Disconnect terminal before the patch arrives. It marks cached data stale. Reauthenticate, negotiate, then subscribe with known revisions:
```json
{"v":"0.1","type":"surface.subscribe","id":"t5","session":"terminal-session-2","payload":{"surface":"home","revisions":{"surface:home":1,"state:home":1}}}
```
Server can replay the patch if authorized and available, or issue fresh snapshots at current revisions. A mismatched baseRevision must not be applied; request resynchronization using the negotiated subscription mechanism.

## 5. Acceptance checks
- Both clients render meaningful controls independently; terminal has no native extension.
- One action updates both clients without inference or UI-tree regeneration.
- Reconnect and missing-patch recovery restore confirmed target.
- Invalid target (e.g. 99), unknown action and unauthorized session fail without changing device state.
- Duplicate invocation does not cause an additional completed side effect.
- Unknown optional extension resolves its fallback; missing required capability produces an explicit error.
- Backend failures and uncertain outcomes are visible; no false success.
- All fixtures run against a simulator. A later Home Assistant adapter maps confirmed service calls and state events into this behavior.
