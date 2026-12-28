# Studio extension review order

The series supersedes the experimental Studio #107 diff. Start both root reviews on main. Each dependent Studio review targets its preceding Studio branch. Retarget dependent reviews to main as their parents land and recheck the resulting diffs.

| Review | Branch | Review focus |
|---|---|---|
| 1 | publish/01-plots | Scientific readers, renderer primitives and the plotting SDK |
| 2 | publish/02-snapshots | Shared snapshots and saved producers, approval, decimal drafts, teardown and stop |
| 3a | publish/03a-conditional-settings (Control Plane) | Lifecycle reservation, conditional HTTP and embedded settings, staging receipt |
| 3b | publish/03b-controls | Per-block command admission, execution isolation, readback, inspector and propagation |
| 4 | publish/04-bindings | Named targets, saved identity, observer and panel lifetimes |
| 5 | publish/05-block-editors | Temporary editors, stopped edits, grouped settings, gestures and reusable controls |
| 6 | publish/06-toolkit | SDK tools, authoring, installed consumer checks and release packaging |

Deploy 3a before enabling 3b writes. Rebuild the embedded module with the same Control Plane sources. The host can load approved extensions independently of npm publication. Review package bytes and approve hashes before enabling an extension. See [control behavior](CONTROL_SERVICE.md) and [authoring](sdk/EXTENSIONS.md).

Run npm ci, npm test and npm run build:web at each Studio tip. At the toolkit tip also run node scripts/check-packed-authors.mjs and the installed TypeScript example checks in the npm workflow. The older qualification and readiness documents record historical evidence.
