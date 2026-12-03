# Faucet: design rationale

**Intelligence on tap.** One independently hosted agent, many interchangeable clients. A client may be a browser, SwiftUI app, terminal, ESP32/LVGL display, or voice interface. Client developers implement semantic primitives and optionally richer combinations; skins are client-side choices, not remote application code.

## Problem
Current agent experiences are commonly tied to a particular conversation UI or application frontend. We want agents to publish ongoing interactive surfaces, with native presentation, discoverable capabilities and shared state. A user can connect from a different device without rewriting the agent or requiring the model to learn each platform's UI toolkit.

## Decisions
| Decision | Rationale | Cost |
|---|---|---|
| Semantic components over visual widgets | Same intent can become a table, list, speech, or physical control | Less precise visual art direction |
| Small core catalog plus extensions | Limits client burden while allowing specialized domains | Versioning and fallback validation |
| Client-owned presentation | Native design, accessibility, responsive and constrained hardware | Different clients need independent renderer tests |
| Persistent surfaces and typed state | Reconnect and concurrent devices without regenerating UI | Revision and authorization complexity |
| Deterministic registered actions | Latency, cost, reliability and validation | Agent developer must expose explicit capabilities |
| Transport-independent message semantics | WebSocket first, potentially MQTT, serial or other bindings | Each transport requires an explicit binding contract |
| Framework-neutral core | Supports deterministic services, Pi Durable, Eve or other runtimes | Adapters must translate lifecycle and persistence |
| JSON initially | Inspectable, easy tooling and language portability | Constrained clients may later need negotiated compact encoding |

## Unknown components
An extension can expose a thermostat contract with a custom renderer on a rich client, while a generic client renders a temperature value and bounded numeric control. A fallback must preserve meaning, actionable behavior, units, validation, authorization and bindings. Some functions genuinely require hardware (camera capture, for example); report that limitation instead of pretending all devices can execute every action.

The agent manifest declares required primitives and optional versioned extensions. Observed usage can produce a development compatibility report: native, fallback, or unsupported. This is preferable to prompting the LLM for an exhaustive component inventory, which cannot guarantee future behavior. Improve the client incrementally, based on real usage and conformance tests. A central marketplace is not required.

## Prior art
A2UI is the closest conceptual precedent: declarative agent-generated UI and client renderers. AG-UI addresses bidirectional agent/client events and state. MCP-UI and MCP Apps bring interactive resources/apps into MCP hosts. W3C Web of Things and Universal Remote Console offer useful precedents for semantic affordances and interchangeable interfaces. Faucet explores their intersection with persistent cross-device agent surfaces, a deliberately semantic core, deterministic actions and constrained device profiles. This is a design hypothesis, not a claim that existing projects cannot support these features. Evaluate reuse before introducing incompatible inventions.

## Runtime boundaries
Home Assistant owns actual device truth. Faucet owns authorized interface projections, subscriptions and action dispatch. Pi Durable can persist agent execution and application documents; it is an optional adapter, not the wire contract. LLM reasoning is needed when constructing or changing interfaces, not for every switch press. The first agent should be deterministic so failures in the protocol can be isolated from model behavior.

## Non-goals
A new agent framework, universal device functionality regardless of hardware, remote executable UI, pixel-perfect parity, cloud marketplace, full offline editing, or a premature stable v1. See ROADMAP.md and spec/open-questions.md.
