# Coding agent instructions

## Read first
Read README.md, DESIGN.md, ROADMAP.md, spec/*.md, and examples/smart-home/SCENARIO.md before changing the architecture. The specification is pre-alpha; illustrative examples are not yet normative wire schemas. Consult spec/open-questions.md before resolving ambiguity.

## Architectural invariants
- Faucet is an interface protocol, not an agent framework, chat UI library, or hosting platform.
- Agent declares semantic intent, state bindings, and actions. Client owns presentation, accessibility, layout and input adaptation.
- No device-specific business logic in the agent. Negotiate capabilities and provide semantic fallbacks; do not branch on user-agent strings.
- No executable remote UI, arbitrary HTML/JS, CSS, or framework-specific component props in the core wire schema.
- Core protocol and client SDK must not import Pi Durable, React, Hono, Home Assistant, or any LLM provider.
- Registered domain actions execute deterministically without mandatory inference. Validate and authorize every invocation server-side.
- Preserve stable node IDs, typed state, ordered revisions and explicit reconnect behavior.
- Custom components are versioned contracts, not downloaded code. Unknown optional extensions resolve recursively; unsupported required functionality is explicit.
- Treat all incoming declarations, patches and action arguments as untrusted. Bound recursion, sizes and resource use; reject unsafe paths and unauthorized subscriptions.
- Never claim exactly-once external side effects merely because execution is durable.

## Proposed workspace
```text
packages/protocol/          # portable schemas, types, fixtures
packages/server/            # sessions, subscriptions, action registry
packages/client/            # transport interface, replica, resolution
packages/transport-ws/      # initial transport binding
packages/adapter-pi/        # optional Pi Durable integration
packages/renderer-react/
packages/renderer-terminal/
examples/smart-home/
conformance/
spec/
```
This structure is a starting proposal, not an existing workspace. Use TypeScript strict mode, pnpm workspaces and ES modules. Keep dependencies minimal. Choose and pin compatible toolchain versions when scaffolding; commit the lockfile. Prefer JSON Schema as the language-neutral contract; generated TypeScript types or validators must not diverge from it.

## Implementation order
1. Record unresolved schema decisions and create versioned schemas, valid/invalid fixtures and tests.
2. Implement framework-independent client/server state and action handling with an in-memory simulated agent.
3. Add WebSocket adapter and integration tests for two simultaneous clients.
4. Build independent React and terminal renderers, including an unknown thermostat extension with primitive fallback.
5. Integrate Pi Durable and Home Assistant only after the deterministic proof works.

Keep commits small. Add tests for malformed messages, incompatible versions, unsupported required components, invalid patches, reconnect, stale state, duplicate action requests, forbidden actions and bounded fallback recursion. Test two clients against the same server, not two copies of business logic. Document wire changes with matching fixtures.

## Definition of done
A feature includes tests, typechecking and updated relevant spec/example files. Do not claim checks passed unless run. Record provisional decisions and their tradeoffs. Avoid implementing later roadmap features until the current milestone works. Do not use real smart-home credentials or trigger actual devices in automated tests.
