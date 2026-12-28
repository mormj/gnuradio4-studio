# Studio panels and block editors · API 1.4 preview

Use the MIT package with Node 22. The browser receives a self-contained ES module. No framework or Studio installation is needed to develop, validate, compose or mock it. For executable schema 3 use this SDK prerelease, a host implementing Studio API 1.4 and the conditional staging Control Plane. Desktop distributions must bundle the matching runtime. Use the installed Studio's reflected type IDs and parameter names.

## A first editor from JSON

Save this as `tone.json`. A control widget declares its presentation. The binding declares access and compatibility. Here Studio selects the instance when the editor opens.

```json
{
  "id": "org.example.tone",
  "version": "1.0.0",
  "panel": {
    "id": "editor",
    "title": "Tone source",
    "configVersion": 1,
    "blockTypes": ["gr::blocks::basic::SignalGenerator<float32>"],
    "bindings": {
      "frequency": {"kind":"parameter","access":"write","self":"tone_frequency","type":"float","minimum":20,"maximum":20000,"unit":"Hz"},
      "level": {"kind":"parameter","access":"write","self":"amplitude","type":"float"},
      "seed": {"kind":"parameter","access":"write","self":"seed"}
    },
    "groups": [
      {"title":"Tone","controls":[
        {"binding":"frequency","label":"Frequency","widget":"log","min":20,"max":20000,"step":1},
        {"binding":"level","label":"Level","widget":"slider","min":0,"max":1,"step":0.01}
      ]},
      {"title":"Noise","controls":[{"binding":"seed","label":"Seed","widget":"number"}]}
    ]
  }
}
```

Install the SDK tarball and esbuild 0.25 locally. Choose an empty staging directory. The form compiler validates the panel and emits an ordinary executable manifest and module. Review these bytes before approval. Copy the directory containing the manifest and module to distribute it. Include the license with your source and distributions.

```sh
npm install ./gnuradio-studio-sdk-1.4.0-beta.1.tgz esbuild@0.25
npx --no-install gr4-build-panel tone.json staging
npx --no-install gr4-approve-panel --check staging org.example.tone 1.0.0
npx --no-install gr4-install-panel staging/org.example.tone/1.0.0 extensions
npx --no-install gr4-approve-panel extensions org.example.tone 1.0.0
```

Supply the absolute path to `extensions` as `GR4_STUDIO_EXTENSION_DIR` before starting Studio. Add the native block to a graph and select it. Choose **Open Custom Editor**, check the field matches, then open the editor. In-app and popout applications use the existing saved panel layout. Each panel has its own ID, configuration and binding map. The inspector is always available. For an application panel omit `blockTypes` and `self`. Choose **Add application panel** in Layout Editor. Use **Edit panel bindings** to repair or change any saved targets.

Form widgets are number, slider, log, knob, toggle, select, meter and status. Use groups of labeled controls and optional unit, choices, step and bounds. Set explicit min and max for ranged widgets. The log minimum is positive. A numeric field understands SI suffixes such as 4.7k. Use decimal strings with no SI suffix for 64-bit integers. Exact integer text is preserved independently of the browser's numeric range input. Select controls can use reflected choices. Range controls support arrows and Home/End. Knobs add vertical drag, Shift for fine motion and the same keyboard range. The initial theme and subsequent updates supply colors. Use built-in plot associations for standard plots next to the editor. The form builder supplies a fixed responsive grid.

## Composed and custom modules

A package directory is `ROOT/<id>/<version>/`. It contains `manifest.json` and up to 16 single-file browser ESM entries. For example, save this manifest and bundle the following source into `instrument.mjs`.

```json
{
  "schemaVersion":3,
  "studioApi":{"major":1,"minMinor":4},
  "id":"org.example.instrument",
  "version":"1.0.0",
  "panels":[{
    "id":"monitor","title":"Signal monitor","entry":"instrument.mjs","configVersion":1,
    "bindings":{
      "gain":{"kind":"parameter","type":"float","access":"write","unit":"dB","minimum":-30,"maximum":20},
      "clock":{"kind":"variable","access":"write","type":"number","optional":true},
      "spectrum":{"kind":"measurement","format":"dataset-xy-json-v1","optional":true}
    }
  }]
}
```

```js
import { control } from '@gnuradio/studio-sdk/controls'
import { decodeSpectrum } from '@gnuradio/studio-sdk/data'

export function mount(root, ctx, initial) {
  const gain = ctx.bindings.gain
  const release = control(root, gain, {
    binding: 'gain', label: 'Gain', widget: 'knob', min: -30, max: 20, step: 0.1
  })
  const status = document.createElement('output')
  root.append(status)
  const unsubscribe = ctx.bindings.spectrum?.subscribe(frame => {
    if (frame.kind !== 'binary') return
    const data = decodeSpectrum(frame.bytes)
    frame.reportSequence(data.seq)
    status.textContent = data.bins + ' bins'
  })
  function update(state) { root.style.color = state.theme.text }
  update(initial)
  return { update, destroy() { release(); unsubscribe?.() } }
}
```

Bundle with `npx --no-install esbuild instrument.js --bundle --format=esm --platform=browser --outfile=staging/org.example.instrument/1.0.0/instrument.mjs`. Preserve notices for bundled libraries. For pure validation import `extensionManifest` from `@gnuradio/studio-sdk/validation` and call `safeParse`. The runtime and packed tools use this same schema. API 1.4 uses the exported TypeScript `ExtensionManifest` and bundled parser. The historical visualization JSON schema covers schemas 1 and 2.

### Bindings and identity

* A parameter matches a reflected field by exact name, optional reflected type and access. An editor declares exact, fully qualified `blockTypes` and a field's `self` name. Studio restricts writable targets by reflection, required access and the submitted node's execution identity. Identity and stream transport internals are reserved. A required incompatible target prevents mounting. Inspect an optional target for undefined.
* A variable resolves by graph ID. Its effective value is the owner's resolved graph value. A write updates a live override through ordinary variable propagation while running. It edits the graph outside the run. Detached updates require an active owner. Graph values do not establish that each downstream block applied its patch.
* A measurement uses the saved transport, format and wire, validated again against the current stream. Each subscription receives complete named frames through the snapshot hub. No inter-stream time alignment is implied. Frames can be shared with built-in plots. Ordered audio has its own host. An absent live source delivers no frames.
* The loader resolves the package from the enabled index only. Graphs store package-qualified IDs and named target records under `bindings`. Channel names never refer to endpoints or run IDs. Saved JSON preferences are independent, versioned, validated and migrated. To upgrade, review the new version, approve it, reload and supply a synchronous `migrateConfig` when changing the config version. A missing module or unsupported migration leaves the saved record available.

### Lifetime and controls

The entry exports synchronous `mount(root, context, initial)` returning `{ update(state), destroy() }`. Render inside the supplied root with HTML, CSS, SVG, Canvas or WebGL. A new execution or changed binding can replace the instance. The host calls update for size, scale, theme, visibility and configuration. Stop animation while hidden. Release resources on destroy, including textures, workers and global listeners. Use `context.signal` for lifetime and `frame.signal` for work on an individual frame. The SDK owns no React root, scheduler, runtime credentials or application query cache.

Use `binding.observe(listener)` to receive current state and subscribe. Keep its disposer. `state()` returns a snapshot. `refresh()` requests a read. Field state distinguishes requested, staged acceptance and effective readback, with pending, stale, unconfirmed and error indicators. An accepted write can remain unconfirmed if the block never applies it, normalizes it, or another writer wins. Use effective values for calibrated output. Server rejects surface as rejected promises. A gesture can supersede intermediate samples. Always send the release value with `finish`. Use separate ordered `write` calls for commands.

```js
const turn = gain.gesture()
await turn.sample(0.5)
await turn.finish(1.5)
const off = gain.observe(({ effective, unconfirmed }) => {
  dial.draw(effective, unconfirmed)
})
context.signal.addEventListener('abort', off, { once: true })
```

The control layer has no dependency on the optional UI library. Use `form(spec)` or `control(container, handle, spec)` from the controls subpath, or consume the same state from a custom renderer. Use `/data`, `/plotting` and `/waterfall` as described in the visualization guide. Use `context.saveConfig(values)` for preferences and `context.report('warning' | 'error', message)` for concise diagnostics. Detached configuration has session lifetime.

### Offline qualification

```js
import { mountExtension, mockControl } from '@gnuradio/studio-sdk/mock-bindings'
import * as editor from './instrument.js'

const gain = mockControl(1)
const host = mountExtension(editor, document.body, { gain: gain.handle })
gain.delay(50)
await gain.handle.write(2)
gain.apply()
gain.refuseNext('Outside native limits')
await gain.handle.write(300).catch(console.info)
gain.disconnect()
gain.reconnect(1)
host.destroy()
```

The mock models explicit acceptance and application. Use the snapshot mock's frame delivery helpers or a measurement fixture for synthetic tests. Verify native reflection, DSP behavior, settings readback, migration, reconnects and the terminal gesture against installed Studio before distributing.

**Approval runs trusted code in the Studio renderer.** It pins the manifest and every reviewed entry by hash. The module has page privileges. Approval is not a sandbox, identity verification or a permission boundary against a malicious executable. Distribute immutable self-contained entries, review dependencies and avoid dynamic code loading. A saved graph alone never installs, approves or enables an extension.
