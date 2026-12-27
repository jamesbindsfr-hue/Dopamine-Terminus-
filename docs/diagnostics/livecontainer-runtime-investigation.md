# LiveContainer runtime investigation (iPhone 11 Pro / A13)

## Scope and status

This note records a packaging/runtime investigation only. It does not change or document exploit, kernel read/write, SPTM/PPL, Momentarius, or transport behavior.

Target reported by the tester: iPhone 11 Pro (iPhone12,3; A13), iOS 27.2.1 (24B156), launched through LiveContainer.

**Evidence limitation:** the raw `krw-load-journal(1).txt` was not available to the repository review session. The sequence details below are the tester's explicit summary of that journal, not an independently inspected raw artifact. Do not treat this note as a hash-verified forensic archive.

## Reported journal observations

- Earlier completed sequences reported Apple Neural Engine error 53: “Program load failed — no memory.”
- Sequence 472 reportedly completed model creation, compilation, and connection selection, then emitted `CLONE_BEGIN`.
- No `CLONE_REPLY` or `CLONE_END` was recorded for sequence 472.
- The app reportedly remained stuck; the device did not reboot and no kernel panic was observed.

These observations establish a missing recorded completion after the logged boundary. They do **not** identify the blocked thread, prove that an ANE request was still in flight, or establish whether the caller, framework, IPC, daemon, or another component stopped progressing.

## LiveContainer process and entitlement model

LiveContainer describes itself as an app launcher/runtime rather than an emulator. Its documented architecture loads a patched guest executable through a `LiveProcess` helper, uses `dlopen` for the guest binary, and invokes the guest entry point. The architecture documentation says `LiveProcess` has the same entitlements as the LiveContainer host. LiveContainer's README also explicitly states that guest-app entitlements are not applied to the host.

References:

- LiveContainer README and limitations: https://github.com/LiveContainer/LiveContainer
- LiveContainer architecture: https://livecontainer.github.io/docs/development/architecture
- LiveContainer JIT-less entitlement diagnostics: https://livecontainer.github.io/docs/faq/jit-less-mode-setup
- Apple entitlement model: https://developer.apple.com/documentation/bundleresources/entitlements

The repository's `Application/Dopamine/Dopamine.entitlements` declares capabilities including an increased-memory-limit entitlement and IOKit user-client exceptions (including `H11ANEInDirectPathClient`). Those declarations describe the app's intended signing configuration; they do not prove that a LiveContainer-hosted guest process receives those entitlements.

### Plausible contribution (hypothesis, not finding)

Because LiveContainer documents that the guest's entitlements are not applied and that the helper runs with the host's entitlements, the actual signed entitlements of the relevant LiveContainer host/helper process may differ from `Dopamine.entitlements`. This is a credible packaging/runtime variable when investigating privileged framework and memory-related behavior.

That mismatch could plausibly affect access to capabilities expected by the app or change the runtime environment. It does **not**, by itself, prove that it caused error 53 or the sequence-472 stall. The successful model creation, compilation, and connection selection reported for sequence 472 also mean that the log summary does not support a simple claim that ANE initialization universally failed.

## Keep the two observations separate

The earlier error-53 events and the sequence-472 missing reply are distinct observations. No causal link is established by the supplied summary. In particular, do not state that earlier “no memory” errors caused the later hang without time-correlated memory-pressure, process-state, or ANE/daemon evidence.

The reported absence of a reboot or panic means this incident should be described as an application/runtime stall on the available evidence, not as a kernel panic.

## Non-invasive evidence needed to distinguish possibilities

Before drawing a cause, collect and preserve the following from the same run, without changing exploit execution:

1. The original, complete journal and probe log, unedited, with file size, timestamps, and SHA-256 recorded at export.
2. Exact LiveContainer version/build, installation source, selected guest container, and whether the launch was JIT or JIT-less (including any iOS 26+ JIT launch script setting).
3. The actual signed entitlements for the LiveContainer host and the process that loads the guest, compared with the repository's `Dopamine.entitlements`. Do not infer effective entitlements from the guest IPA's plist.
4. A process sample of the guest-hosting process while stuck, including all thread backtraces and wait states.
5. A contemporaneous sample of `aned` and relevant ANE framework/system log entries, with timestamps.
6. Memory-pressure and jetsam evidence around the earlier error-53 events and sequence 472.
7. The app's effective bundle identifier, executable path, container path, and process identity as observed at runtime, so LiveContainer's guest-loading context can be distinguished from a normally installed app.

A process sample showing a thread blocked in an ANE framework call, plus corresponding daemon/IPC evidence, would support an ANE-side stall hypothesis. A sample showing a different wait or lock would point elsewhere. Missing log markers alone cannot make that distinction.

## Compatibility statement

The repository README currently advertises a broad firmware range that includes 27.2.1 for A12/A13. That repository text is not direct test evidence. This investigation does not verify or certify iOS 27.2.1 (24B156) compatibility, either when installed normally or when launched through LiveContainer.

## Change decision

No runtime code change is justified by the currently available evidence. In particular, no change to exploit execution, ANE operation behavior, kernel transport, synchronization, or timeout/teardown behavior should be made on the basis of missing log markers alone.

This commit adds only this investigation note. It does not alter the app, signing configuration, entitlements, build, or runtime behavior.
