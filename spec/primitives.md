# Semantic primitives — draft

Every node has a stable ID, type and typed properties. Clients own layout, styling and accessibility; semantic importance and presentation preferences are advisory.

| Type | Intent |
|---|---|
| text | Readable content |
| group | Related elements |
| value | Typed datum or measurement |
| status | Condition and severity |
| collection | Identified items |
| action | Registered operation |
| input | Typed information |
| range | Bounded numeric input |
| choice | Enumerated alternatives |
| series | Ordered observations |

Example: `{"id":"temperature","type":"value","label":"Indoor temperature","value":21.5,"unit":"Cel"}`.

Baseline clients support all ten; constrained clients negotiate subsets. Values can bind to state paths. Inputs express constraints; server revalidates submissions. Formal schemas and accessibility requirements follow implementation experiments.
