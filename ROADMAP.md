# Roadmap

## 0 — Specification
- [x] Initial design draft
- [ ] Formal JSON Schemas, fixtures, versioning and conformance decisions

## 1 — Reference runtime
- [ ] pnpm TypeScript monorepo: protocol, server, client
- [ ] WebSocket transport, snapshots, patches and reconnect
- [ ] Deterministic action registry
- [ ] Simulated deterministic agent

## 2 — Smart home
- [ ] Pi Durable adapter with pinned experimental dependencies
- [ ] Home Assistant read-only integration, then scoped light and thermostat controls
- [ ] Independent React and terminal renderers

## 3 — Portability
- [ ] Concurrent clients and reconnect tests
- [ ] Thermostat extension with functional primitive fallback
- [ ] Discovery and compatibility reports
- [ ] ESP32 constrained profile

## First milestone acceptance
One agent serves identical semantic functionality to React and terminal clients without device-specific application logic. Actions update backend state and both clients without inference. Unknown optional extensions fall back. Reconnect restores current state. Invalid or unauthorized actions fail.

Proposed stack: TypeScript, pnpm, JSON Schema, Hono/WebSocket, Pi Durable, React, terminal renderer, Docker. Proposed license: Apache-2.0 (not yet applied).

Non-goals: marketplace, hosted platform, new agent framework, arbitrary remote code, full offline mutation, formal v1 standard.
