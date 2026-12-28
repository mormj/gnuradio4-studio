# Local review stack

The original Studio contribution starts at 0dd4f718. Use the local refs as review tips in order. The reviewed build was c3d4d97. The archived branch archive/external-viz-d9e71e8 includes the two subsequent fixes. Studio stays checked out on external-viz.

| Review | Parent → local tip | Scope and regression gate |
|---|---|---|
| 1 | 0dd4f718 → cc02372 | Existing scientific plotting, readers and common renderers. SDK plotting and decoder tests. |
| 2 | 1 → sdk/snapshots | Saved producers, independent panels, shared snapshot hub, approval, restoration, graph upgrades and F1. Panel host, hub, graph and exact text tests. |
| 3a | Control Plane main 9c2302b → sdk/conditional-settings | Conditional staging through the existing HTTP and WASM route. Delayed restart and settings tests. |
| 3b | Studio 2 + deployed 3a → sdk/controls | Execution-scoped control service, inspector, propagation and panel writes. Queue and readback tests. |
| 4 | 3b → sdk/panels | Named bindings, graph persistence, lifecycle and host services. Contract, identity and cleanup tests. |
| 5 | 4 → sdk/editors | Editor discovery, authoring and binding choices. Document round trips. |
| 6 | 5 → external-viz | Optional controls, declarative composition, independent packages, tools and qualification. Pack, install, browser and native tests. |

1 and 2 retain the original review history. Use the hash boundaries for historical diffs. The conditional mode is a protocol dependency for live editing. A matched runtime and host can be deployed locally without publishing either repository.
