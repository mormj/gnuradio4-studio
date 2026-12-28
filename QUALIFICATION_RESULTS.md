> Historical qualification of the earlier package. See [the current review order](PR_STACK.md) for the superseding series.

# Independent qualification

The historical comparison is the completed #107 developer qualification at c3d4d97 with the 1.3 SDK. The inherited branch also had two later document and transfer fixes. The comparison uses the frozen original verified trace, the same widget on the integrated Studio host and a new independent SDK 1.4 beta.1 project. Native HTTP, native plugins, a loopback Studio dev server and headless Chromium were used for live runs. Release web and desktop renderer builds were checked separately.

## Capability matrix

| Capability | Reviewed #107 | Integrated local stack and evidence |
|---|---|---|
| Scientific plots and snapshots | Shared renderers, producer-associated panels, multiple subscribers | Same hub and existing plot exports. Two independent EQ spectra and a built-in mirror used two unique measurement URLs. |
| Control-only application, F2 | A widget needed one producer, including a widget that never subscribed | Four native edits in controls.gr4s with zero measurement sockets and zero stream declarations. |
| Named targets | One producer and its settings allowlist | Multiple optional or required measurement, variable and parameter slots, including automatic owner fields. Receiver decoded two independent sources. |
| Exact integers, F1 | A decimal seed beyond Number precision failed before dispatch | Seed 9007199254740993 survived write, native readback and reopen. The generated form accepted 18446744073709551615, flagged overflow and recovered with 101. HTTP tests exercise signed minimum, signed maximum and unsigned maximum. |
| Command ordering, F3 | Older request could win, displays diverged | Ordered patches converge in the replay. Continuous input coalesces within a gesture. Tests cover rejection, supersession, ordered commands and final delivery. |
| Setting state | Local drafts and staging promise | Shared requested, accepted, observed, pending, stale, error and unconfirmed state. Mock application is independently delayed. |
| Execution replacement, F4 | Client-side identity checks | Native delayed request rejected with 409, replacement gain remained 0. A second client wrote 5, the open editor observed it and wrote 4 using fresh handles. |
| Persistence, F5 | Version 2 producer and preferences, widget upgrades | Version 2 graph with separate binding targets, migration of preferences, restoration, disabled and altered bytes. Graph tests cover rebinding and identity changes. |
| Reconnect, F6 | Transient built-in legacy endpoint on restart | The store suppresses legacy fallback while waiting for authoritative descriptors. Original browser script recovered frames and observed managed URLs. Some closing managed sockets returned 409. |
| Authoring, F7 | Public visualization fixture and low-level parent settings | Plain JSON compiler, optional controls, independent mock host and native deployment. UI probe opened a reflected editor and saved a user-selected frequency binding. |
| Block editors and applications | Package discovery for visualization sources | Two independent instances of one editor, live rack and block editor, a generic assignable dial and built-in fallback. Existing application popout presents a saved editor layout. |
| Runtime footprint | Headless DSP with block-owned transport | Existing native plugin model. Conditional settings implemented in Control Plane. The lab adds a separately built DSP plugin. |

## Application coverage

| Package | Live check |
|---|---|
| A · Signal path | Changed oscillator frequency, waveform and compressor bypass. Gain uses the reflected amplitude. |
| B · Compressor | Three independent live meters, transfer characteristic, controls and bypass. Bypass drove measured reduction to zero. |
| C · Parametric EQ | Pointer edits sent native frequency writes. Increasing one gain by 12 dB changed the measured peak by 11.965 dB. The other EQ stayed at 0 dB. |
| D · Receiver | Both synthetic channels delivered distinct spectra. The graph rate edit propagated 46000 to the reference generator. |
| E · Effects rack | Threshold readback tracked the compressor editor. Meter sources were shared. The detached layout received live signals and a makeup write. |
| F · Reusable dial | Independent instances target tone frequency and the sample-rate variable. The parameter instance tuned the native source to 880 Hz. |
| G · Generated oscillator | The JSON editor loaded against the reflected native type and edited exact settings. The saved receiver layout pairs it with scientific displays. |

The OOT qualification used the public tarball in its own lockfile and a normal installed plugin interface. Runtime examples import no Studio implementation paths. The earlier bench attributed 73 of 185 non-instrumentation runtime lines to integration, plus 30 build lines. In this lab six custom packages share a 233-line browser module and a 51-line build and manifest script. The seventh uses 26 lines of JSON and zero handwritten frontend lines. These are physical line counts for a different set of applications. They do not measure author hours.

## Repeating the earlier workload

The old widget issued three bursts of 24 discrete edits at a nominal 8 ms cadence. We replayed the original module using an updated Playwright route matcher for query strings. The original trace recorded 72 accepted posts, one missed terminal value and approximately 108–109 posts/s. The integrated trace retained every discrete call, converged on all three terminal values and handled 46–50 posts/s. The older host GET count included identity checks. The new count also includes shared readback.

| Measurement | Reviewed trace | Integrated trace |
|---|---:|---:|
| POST median / p95 | 9.44 / 10.39 ms | 9.17 / 10.89 ms |
| Burst durations | 222 / 220 / 222 ms | 483 / 508 / 522 ms |
| GETs during bursts | 48 / 48 / 49 | 58 / 55 / 56 |
| Request to acknowledgement p95 | 34.8 / 32.9 / 34.2 ms | 272.5 / 298.7 / 311.6 ms |
| Later readback | 1023 / 2022 / 3023 | 1023 / 2023 / 3023 |

**Ordered bursts have a measurable latency regression.** Per-request transport times remained similar. Serialization added queue time. Use gestures for continuous edits and keep commands ordered. The full legacy rerun also covered simultaneous native and module edits, reconnect, stop with a held request, fresh execution, config upgrade and detached display. Concurrent writers converged on the same runtime value in that run. Another ordered replay took 486–491 ms per burst. The raw logs include the managed WebSocket teardown responses.

## Interactive measurements

- The first compressor drag emitted 22 changes and a release. Two threshold POSTs reached the server. The rack showed the final −21 dB. A second gesture issued 180 timed input events and a terminal −11 dB. Studio sent 86 settings writes and 152 settings requests in 2.294 s, about 37.5 writes/s. Native acceptance and the second control's readback were both checked.
- The timed browser handlers took 3.05 ms median and 3.31 ms p95. CDP TaskDuration advanced 1.448 s during the 2.294 s interval, about 63% main-thread task occupancy. The long-task observer reported zero entries. JS heap grew by 18.65 MB over this short uncollected interval. TaskDuration includes other renderer work. This metric excludes compositor and separate DSP process CPU.
- Two spectra delivered 15.93 updates/s each over 2.51 seconds with 150 animation intervals at 16.67 ms p95 and zero observed long tasks. Browser-reported heap was 64 MB at both ends. The script first edits the live filter and then samples steady plotting. The compressor stress runs during live meter and curve rendering. A separate mixed run requested 8 ms producer updates and edited gain during plotting. Two received spectra each averaged 46.96 Hz over 2.51 seconds while 180 timed input events and release produced 80 settings POSTs. Input handling p95 was 0.9 ms, frame interval p95 was 16.67 ms and the observer reported zero long tasks. The final −6 dB request was accepted. See mixed.json for actual cadence and requests.
- Seven hide/show cycles reacquired three distinct measurement streams per mount. No settings reads occurred during the measured hidden intervals after the release grace period. The document count stayed at one, listener count at 721 and DOM size at 3159–3161. After forced GC heap grew from 19.62 to 20.84 MB. A longer soak is required to distinguish retention from runtime warm-up.
- The synthetic native monitor observed a throughput of 48000.93 samples/s idle and 48000.83 samples/s during 185 settings writes over 30 and 33 intervals respectively. The interactive range widened to 47798.5–48203.5 samples/s. The 8192-sample windows measure throughput only. Physical loopback latency, scheduler deadlines, underrun counts and device jitter remain unmeasured.

## Reproduce

See the separate Studio DSP Lab README for the native prerequisites, ordinary host configuration, single-package commands and replay. In the local workspace the lab is under `.work/sdk-apps` at the superbuild root. The review archive has a clean copy with its SDK tarball, seven disabled packages, five graphs, plugin source, replay drivers, original project, screenshots and raw traces. Use the archived evidence before regenerating results. Run the native tests with matching installed plugins.

```sh
npm ci
npm run build:web
npm run desktop:build
npm test -- --maxWorkers=4
npm run lint
npm pack ./sdk
```

In the Control Plane build use `ctest --test-dir build --output-on-failure -j2` with the matching native plugin path. In particular run `ctest --test-dir build -R 'DelayedSettings|Conditional|BlockSettings' --output-on-failure`. The native suite passed 259/259 including the deterministic old-run case. All five intermediate Studio tips and the integrated host passed web builds and their suites. See [PR stack](PR_STACK.md) for counts. The final integrated suite passed 911 tests. A clean standalone installation passed both Node tests covering seven entry imports, saved targets, delayed acceptance, refusal and replacement. The separate mock browser test exercised release and recovery. Lint produced 13 fast-refresh warnings and zero errors. Vite warned about the large application chunk.

The traces are local, short, synthetic and subject to scheduling variation. Session, node and run IDs in HTTP evidence are test-local. The comparison uses the earlier qualification environment and the matched Control Plane build required for conditional staging. It estimates end-to-end behavior and cannot isolate the cost of a single frontend function.
