> Historical qualification of the earlier package. See [the current review order](PR_STACK.md) for the superseding series.

# Release decision

Local engineering review can proceed. Use the [stack](PR_STACK.md) and [qualification](QUALIFICATION_RESULTS.md) together. The existing Studio checkout contains the integrated host. The matching server is a separate local Control Plane change. Operators can review the seven packages in the independent lab against this pair.

| Change | Assessment | Evidence and decision still needed |
|---|---|---|
| PR 1 · Plots and delivery | Ready for source review | Build and 810 tests passed. The common producer identity is already part of the renderer work. Compare renderer output on supported graphics backends. |
| PR 2 · Producers and subscriptions | Ready for source review with follow-up | Build and 896 tests passed. F1 covers exact decimal drafts. Include the tested F6 lifecycle fix in this review. Confirm graph v2 rollout and long-running teardown behavior. |
| PR 3a · Conditional settings | Ready for independent protocol review | Native suite 259/259. HTTP and embedded mode use a lifecycle reservation. Test the packaged embedded runtime and coordinate deployment before enabling dependent hosts. |
| PR 3b · Shared controls | Ready for correctness review, performance work outstanding | Build and 898 tests passed. Current and delayed identity cases pass. Legacy ordered input p95 exceeds 300 ms on one burst. Establish a discrete queue latency target. |
| PR 4 · Named panels | Ready for integration review | Build and 902 tests passed. Verify old graph migration policy, repaired targets and longer resource lifetimes across host variants. |
| PR 5 · Block editors | Ready for experimental review | Build and 902 tests passed. Live owner selection, detached readback, missing module and tamper paths covered. Native desktop shell and accessibility matrix remain open. |
| PR 6 · SDK, controls and lab | Ready for local beta review | Clean npm installation, independent DSP build and seven imported packages. Repack matched the lab bytes. Review the API surface, operator documentation and independent archive together. |

## Integrated Studio

**Qualified for local experimental deployment** on the matching native HTTP build. The host passed 911 tests. The native DSP probes verified data, interaction and restart protection on a stock host configured through the extension directory. A second settings writer was observed through polling. Writers in separate renderers have independent queues. A readback can include a different writer's latest value. Revision-aware collaboration needs an explicit consistency contract. The graph variable fan-out and independent measurement streams provide neither transactions nor time alignment.

The review keeps the old flowgraph and visualization migrations. Conditional staging must ship in the runtime before this Studio build is enabled for live controls. Pin compatible host, runtime, plugin ABI, saved graph and approved extension versions together. Rollback uses the corresponding graph backup and reviewed extension directory with the previous host. See [migration](MIGRATION.md) for details.

## Experimental SDK

**Conditional go for a matched prerelease after maintainer approval.** Use the 1.4 beta artifact and type definitions in the independent archive with the Studio API 1.4 host. Keep prerelease versioning and the existing release digest gate. The packed SDK SHA-256 for this local review is `87ef86b7316d05cf28e1c735bd697ec7027ad629deabf5a0a76440a58ef501d1`. The final pack only trimmed a trailing blank line in the type definitions compared with the live run. Reinstallation and rebuilding reproduced every executable entry byte for byte. Pin the reviewed SDK bytes, build and validate in a clean directory, review the compiled module and manifest, install disabled and approve the exact files. Execute only trusted packages. Renderer privileges apply to module code. Approval pins reviewed bytes and offers no sandbox.

## Stable SDK

**Hold.** The review identified the following publication gates.

- Agree on gesture termination, readback and maximum queue delay for discrete input. Retain explicit rejection for queue saturation. Test multi-client interference over a slower connection. Define whether later clients require revisions, subscriptions or compare-and-set.
- Qualify long-duration remount and streaming memory behavior, and measure concurrent edit and plot load across several browsers and display scales. Review managed socket teardown 409s. Resolve the outstanding fast-refresh warnings and review the large production bundle.
- Exercise a packaged desktop shell and a rebuilt embedded WebAssembly host. Include pointer cancellation, keyboard navigation, screen reader operation and package rollback across supported operating systems. Test beta graph files with the declared upgrade and downgrade policy.
- Repeat with isolated native scheduling instrumentation and real audio hardware before making device latency or underrun claims. The current 48 kHz synthetic experiment covers average throughput and window spread.
- Freeze the versioned public contract, including upgrade policy and any conditional protocol compatibility range, after external author feedback. The lab includes a single-band EQ and representative synthetic radio channels. Studio can run without the lab DSP plugin.

All branches and SDK artifacts remain local. Publication, merge and deployment approvals are independent of the technical assessment.
