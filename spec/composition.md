# Composition — draft

Extensions are namespaced, versioned semantic contracts with typed properties and declarative fallback trees.

```json
{"id":"thermostat","type":"home.thermostat","version":"1","props":{"current":21.5,"target":22},"fallback":{"id":"basic","type":"group","children":[{"id":"current","type":"value","label":"Temperature","value":21.5,"unit":"Cel"},{"id":"target","type":"range","label":"Target","min":15,"max":30,"step":0.5,"value":22,"action":"home.setTemperature"}]}}
```

Resolve compatible native renderers first, otherwise recursively resolve fallbacks. Preserve actions, state bindings and constraints. Explicitly report unsupported required capabilities; never silently hide safety information. Bound nesting depth, payload size and node count; reject cycles. No executable remote extensions.

Agent manifests advertise required primitives and optional extensions. Combine manifests with observed usage to generate client compatibility reports. Native renderers progressively enhance the baseline experience.
