# LiveContainer runtime investigation (iPhone 11 Pro / A13)

## Scope and status

Target reported by the tester: iPhone 11 Pro (iPhone12,3; A13), iOS 27.2.1 (24B156), launched through LiveContainer.

The repository includes the uploaded `krw-load-journal.txt`. The findings below are based on that file; it was not independently hash-verified at export.

## Journal observations

- Sequence 471's clone load returned ANE error 53 (“Program load failed — no memory”).
- Sequence 472 completed model creation, compilation, and connection selection, then wrote `CLONE_BEGIN` at `1798388914.446309`.
- The journal ends immediately after that entry: there is no `CLONE_REPLY`, `CLONE_END`, or later sequence-472 event.
- The report is of an app stall, without a reboot or kernel panic.

This establishes that progress stopped after the clone-load boundary in the captured log. The log alone does not identify the blocked thread or prove whether the framework, IPC, daemon, or caller stopped progressing. The immediately preceding error 53 is relevant context, but does not prove it caused the stall.

## Upstream implementation comparison

- [Momentarius](https://github.com/staturnzz/momentarius) describes itself as an A12/A13 PPL bypass. Dopamine 3.x includes the A13 Momentarius implementation. This is a separate exploit stage from the ANE clone load where sequence 472 stops.
- The [Dopamine-Terminus 3.x source](https://github.com/Mariaax/Dopamine-Terminus/blob/3.x/Application/Dopamine/Exploits/Terminus/sources/krw/transport.m) uses the same direct ANE `loadModel:sandboxExtension:options:qos:withReply:` selector. Its 60-second semaphore timeout is reached only after the selector invocation returns, so it cannot bound a selector call that itself blocks. Upstream Dopamine 3.x contains Momentarius but not this Terminus transport, and therefore offers no alternate Terminus load path to apply here.
- The target transport now dispatches that invocation off the caller thread and bounds both the invocation return and reply by the existing timeout. On timeout it logs whether either stage completed, retains the potentially in-use objects, and stops later clone loads rather than retrying or tearing down an outstanding request. This prevents an indefinitely blocked selector from holding the caller indefinitely; it does not guarantee that the ANE daemon recovers or that the jailbreak succeeds.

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

That mismatch could plausibly affect access to capabilities expected by the app or change the runtime environment. It does **not**, by itself, prove that it caused error 53 or the sequence-472 stall. Successful model creation, compilation, and connection selection also do not establish that the later clone-load request can complete.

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
