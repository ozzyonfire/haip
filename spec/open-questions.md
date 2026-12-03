# Open protocol questions

These are deliberately unresolved. Record decisions with rationale and update schemas, examples and tests together. Do not interpret illustrative JSON fields as finalized requirements.

## P0 — before freezing initial schemas
| Question | Starting recommendation |
|---|---|
| Source of truth for schemas and TypeScript types? | Versioned JSON Schema with generated or checked types |
| Envelope fields, error codes, message correlation? | Use protocol.md and scenario as candidate fixtures; define required fields per message |
| Binding and action argument mapping? | Explicit state stream + JSON Pointer, typed references, no arbitrary expressions; define how range/input values map to action args |
| Primitive property constraints and units? | Typed schemas; evaluate UCUM for measurements |
| Baseline versus constrained profiles? | Baseline all ten primitives; negotiate subsets and report unmet required capabilities |
| Extension schemas, versions and fallback identity? | Namespaced versioned contracts; test recursive resolution, collisions, identity and functional equivalence |
| Snapshot/patch revision semantics? | Per-stream monotonic revision, atomic RFC 6902 patches, explicit resync; no cross-stream transaction promise |
| Action identity, authorization, errors and confirmation? | Server registry, scoped identities, typed arguments, explicit result and confirmation challenge semantics |
| Resource limits? | Negotiated maxima for message bytes, nodes, nesting and collections; bounded patch application |
| Security of JSON paths? | Reject dangerous object mutation paths, validate after applying patches, restrict state access to authorized projections |

## P1 — before real backend integration
- Authentication transport binding, token lifetime, TLS, session resumption and revocation.
- Whether surfaces belong to an agent, user, shared workspace or session; explicit authorization model.
- How subscription links surface streams to state streams, including missing data and initial snapshot ordering.
- Replay retention and server restart behavior; reconnect guarantees without durable log availability.
- Deduplication scope, expiry, persistence and conflict handling when a key is reused with different arguments.
- Concurrent commands, stale writes, expected revision and backend reconciliation.
- How pending, failed and uncertain device actions appear semantically.
- How Pi Durable persists documents and handles recovery in its pinned version; external effects remain independently reconciled.
- LLM generation: incremental drafts versus committed valid trees, repair strategy and limits.

## P2 — after portable reference clients work
- MQTT/serial transport contracts, compact encoding, constrained memory and offline read-only caches.
- Component catalog discovery, schema distribution, compatibility reports and optional registry.
- Cross-agent discovery, authentication federation, agent input streaming and lifecycle outside a single process.
- Accessibility conformance, voice interaction, hardware affordances, media and complex domain components.
- Licensing and package naming; Apache-2.0 proposed, not yet applied.

## Decision discipline
Prefer the smallest interoperable behavior that supports two genuinely different clients. Avoid transport-specific requirements in semantic types. When uncertain, document a provisional assumption and add an experiment rather than building a general-purpose abstraction.
