# Research and prior art

Starting points from project discussions. Links are references for further investigation, not pinned dependencies or verified claims about current releases. Before implementing an adapter, consult upstream docs and pin an exact compatible version.

| Project | Link | What to investigate |
|---|---|---|
| A2UI | https://a2ui.org/ | Declarative component catalogs, data binding, native client rendering, surface lifecycle |
| A2UI repository | https://github.com/a2ui-project/a2ui | Schemas, reference renderers, opportunities for reuse |
| AG-UI | https://github.com/ag-ui-protocol/ag-ui | Bidirectional agent event stream, state, human interaction |
| MCP-UI | https://mcpui.dev/ | Interactive UI resources and host integrations |
| MCP Apps | https://github.com/modelcontextprotocol/ext-apps | Sandboxed app model, permissions and lifecycle |
| W3C Web of Things | https://www.w3.org/TR/wot-thing-description/ | Properties, actions, events, transport bindings |
| OpenURC | https://openurc.org/TR/uch1.0/ | Historical universal controller and abstract UI approach |
| Pi Durable | https://github.com/earendil-works/pi/tree/main/packages/durable | Durable agent execution, document state, subscriptions, recovery; experimental API |
| Vercel Eve | https://github.com/vercel/eve | Agent developer experience, durable execution and channel abstraction |
| Vercel AI SDK | https://ai-sdk.dev/ | Model-neutral tool execution and streaming |
| Home Assistant | https://developers.home-assistant.io/docs/api/websocket/ | Device state subscriptions and authorized service operations |
| LVGL | https://lvgl.io/ | Potential constrained graphical renderer |
| JSON Schema | https://json-schema.org/ | Portable validation and interoperable schemas |
| RFC 6901 | https://www.rfc-editor.org/rfc/rfc6901 | JSON Pointer |
| RFC 6902 | https://www.rfc-editor.org/rfc/rfc6902 | JSON Patch |

Faucet does not require any of the agent frameworks or UI protocols listed above. The research task is to determine which existing abstractions can be reused or adapted, and whether Faucet's semantic, cross-device and persistent-surface goals warrant distinct wire semantics.
