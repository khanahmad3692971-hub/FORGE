# FORGE — Master Roadmap, Status and Verification Plan

**Single authoritative roadmap** · **Assessment date:** 6 December 2026 · **Source delivery:** `v0_1_12` · **Package version:** `0.1.0`

This file consolidates the active roadmap, current project status, feature-weighted completion estimate, stage history, audit findings, known issues, recommendations, and the final acceptance checklist. It replaces the separate live-status documents `FORGE-ROADMAP-V4.md`, `COMPLETION-ESTIMATE.md`, `PROJECT-STATUS.md`, and `INDEPENDENT-REAUDIT-2026-12-06.md`. Stage-specific implementation notes (`S3-ANDROID-SIGNALING-IMPLEMENTATION.md` and `S4-WINDOWS-INPUT-IMPLEMENTATION.md`) remain supporting technical records; they do not override the status in this file.

> **Status rule:** a stage is complete only when its stated acceptance evidence exists. Source code, static checks, mocked tests, and sandbox tests are useful evidence, but they do not prove native Windows behavior, Android compilation, device connectivity, or real gameplay.

---

## 1. Executive status

| Measure | Current result | Meaning |
|---|---:|---|
| Feature-weighted implementation estimate | **66.3%** | Estimated source/product implementation across the complete FORGE vision |
| Real Windows/Android verification | **0%** | No successful real-PC or real-phone acceptance evidence has been recorded |
| Current open major milestones | **4** | Finish S4, then S5, S6, and Stage 12 |
| Latest full Node test run | **221 total: 212 pass, 0 fail, 9 skip** | Run directly with Node in the review sandbox; not through pnpm |
| Focused S4 input tests | **27/27 pass** | Mocked/injected adapters; not native Windows driver proof |
| Current-source integrity | **303/303 entries pass** | Hash manifest and renderer snapshot verified |

**Product maturity:** FORGE is a substantial Windows-first prototype, not a production-ready release. The desktop UI and host architecture are considerably further along than Android device validation and native controller integration. The earlier qualitative engineering-professionalism assessment was **6.5/10**; this is a judgement about prototype maturity, not a formal quality certification.

### What the percentage does and does not mean

The 66.3% estimate is a feature-weighted engineering estimate. It is not a measure of lines of code, test pass rate, or real-world reliability. The 0% hardware figure is deliberately separate: no Windows native input, FFmpeg capture, native `node-datachannel`, Android APK, or real phone-to-PC session has been accepted on physical hardware.

---

## 2. Completion estimate by product area

The weights sum to 100%. The weighted total is 66.3%.

| Area | Weight | Estimated completion | Current basis | Remaining work |
|---|---:|---:|---|---|
| Desktop workspace and UI | 15% | **88%** | Electron shell, navigation, renderer screens, settings, controls UI and branding; renderer/source checks pass | Build and run the Windows app; validate persistence, window behavior, accessibility and responsive layouts |
| Game library and Add Game | 12% | **70%** | Executable selection/validation, metadata ranking, artwork, persistence and guarded launch logic | Test providers, offline artwork, real game import, restart persistence and launch on Windows |
| Controls and input | 10% | **60%** | Koffi/Win32 `SendInput` source, XUSB report mapper, provider boundary, keyboard fallback, ordered frame processing and release/error handling | Select a supported signed virtual-gamepad driver/provider and verify real Windows keyboard/mouse and controller output |
| Streaming | 15% | **50%** | FFmpeg capture/encoder selection, audio command generation and stream lifecycle source | Bundle/locate FFmpeg, verify capture/audio/encoder fallback/frame pacing and sustained performance on Windows |
| Device connectivity | 20% | **75%** | Host offer/ICE/session wiring and Android authenticated signaling/playback/input hookup are implemented in source | Load native `node-datachannel`, configure ICE/TURN and prove direct and relay sessions with a phone |
| Android receiver | 12% | **55%** | Activity, Keystore-backed identity, pinned WSS, pairing recovery, signed SDP/ICE and media/input hookup source | Add/build with a usable Gradle toolchain; install on a phone and verify audio/video/touch/lifecycle/reconnect |
| Updates and release | 8% | **55%** | Local patch/backup/restore, manifest tooling and package staging source | Run PowerShell and Windows packaging; configure production signing key, endpoint, installation/update/rollback |
| Build, tests and docs | 8% | **65%** | Lockfile, diagnostics, source manifests, static Android tests and S3/S4 implementation notes | Run frozen pnpm install, full typecheck/build/test, Android build, CI and device tests |

Calculation: `0.15×88 + 0.12×70 + 0.10×60 + 0.15×50 + 0.20×75 + 0.12×55 + 0.08×55 + 0.08×65 = 66.3`.

---

## 3. Milestone board

| Milestone | Status | What exists | Exit criteria |
|---|---|---|---|
| S1 — PC WebRTC transport and session orchestrator | **Sandbox source done; hardware VERIFY** | Host offer creation, answer/ICE handling, media publisher, ordered input channel and one-active-session lifecycle | Real Windows native `node-datachannel` connects to the Android receiver and exchanges media/data |
| S2 — Capture follows session lifecycle | **Sandbox source done; hardware VERIFY** | Capture starts only after transport connection; stops on disconnect, signaling close, failure, replacement and shutdown; held inputs reset | Actual FFmpeg video/audio capture starts/stops cleanly during a real device session |
| S3 — Android signaling client | **Source implemented; Android build/device VERIFY** | OkHttp WSS, certificate pin, device identity, `forge://pair`, authenticated host identity, signed SDP/ICE, reconnect and playback/input hookup | Android Gradle build succeeds; APK installs; pairing, signaling, playback and reconnect pass on a real device |
| S4 — Native input sinks and mapping | **In progress** | Windows `SendInput` source, XUSB report mapper, optional provider contract, keyboard fallback, ordered processing and fail-safe release | Supported signed driver/provider selected and integrated; real Windows input and game compatibility proven |
| S5 — Network traversal and telemetry | **Not started as a milestone** | Some session state and host system stats exist; current ICE server list is empty | Configurable STUN/TURN, live RTT/ICE telemetry, GPU telemetry, FFmpeg packaging configuration and CI workflow verified |
| S6 — Product UI completion | **Not started as a milestone** | Polished shell and current Controls/Library/Remote Play screens | Live session card, artwork picker, responsive wrapping fixes and browser-harness screenshots accepted |
| Stage 12 — Final acceptance | **Not started** | Ordered checklist in Section 8 | All nine real PC/phone/installer acceptance steps pass with captured evidence |

**Important sequencing:** Finish S4 before moving to S5. Then complete S5, S6, and finally Stage 12. Stage 12 is one major milestone containing nine ordered verification substeps, not nine separate roadmap milestones.

---

## 4. Implemented work and key repairs

### 4.1 Host WebRTC and session lifecycle (S1)

- A paired receiver's `session.open` causes the host to create and send an SDP offer.
- ICE candidates arriving before the SDP answer are buffered (maximum 64) and applied after the remote description is set.
- Only the paired peer and current session ID are accepted; stale callbacks from a replaced session are ignored.
- `node-datachannel` `0.33.7` is declared in the host package and lockfile. Native module loading is lazy so the desktop app can still start if the native binary is unavailable.
- H.264 video and Opus audio tracks are published through the WebRTC transport abstraction; the input data channel is wired to the host input manager.
- The transport has not yet been loaded on a Windows machine. The host test uses a fake transport.

### 4.2 Capture lifecycle (S2)

- Capture starts only after the WebRTC transport reports `connected`.
- Capture stops on disconnect, signaling close, failure, session replacement and app shutdown.
- A capture failure fails the session instead of leaving an apparently connected but silent stream.
- Tests use fake capture. Real FFmpeg execution, audio capture, encoder selection and sustained frame delivery remain unverified.

### 4.3 Android signaling (S3)

- Persistent Ed25519 receiver identity is protected using an Android Keystore AES-GCM key.
- The receiver parses `forge://pair` links and validates host address, port, certificate fingerprint, host ID and PIN.
- OkHttp uses WSS with exact host-certificate fingerprint pinning and authenticated device identity.
- Session messages use signatures and validate sender/recipient/session IDs, timestamp and sequence order.
- The Android client handles SDP answer, ICE, reconnect, remote audio/video hookup and the `forge-input-v1` data channel.
- Host `auth.ok` includes the authenticated host identity and current pairing-grant state, enabling recovery when a phone misses the original pairing acknowledgement.
- Android source has static/resource checks and small Kotlin smoke tests, but no Android Gradle build or phone test has been completed.
- Detailed source record: [`S3-ANDROID-SIGNALING-IMPLEMENTATION.md`](S3-ANDROID-SIGNALING-IMPLEMENTATION.md).

### 4.4 Input pipeline (S4)

- `windows-send-input.ts` calls Win32 `SendInput` through Koffi for keyboard scan codes, mouse movement, buttons and wheel pulses. Held keyboard/mouse inputs are tracked and released during teardown.
- `gamepad-report.ts` maps normalized controls into an XUSB-style report with button bits, triggers and stick axes.
- `virtual-gamepad.ts` defines the optional driver-provider contract. No production driver/provider is currently bundled.
- If the provider is missing, the effective mapper switches from controller output to keyboard mapping without changing the user's saved preference. The Controls UI reports the fallback.
- Input frames are serialized in arrival order; provider writes and releases are serialized; stale channel callbacks are ignored; accepted frames drain before reset.
- Unexpected input-channel closure resets held controls. Release attempts continue across keyboard and gamepad sinks even if one fails.
- Android touch supports multi-pointer tracking, D-pad direction changes, cancellation, focus-loss and view-detach release paths. A bounded sender queue fails closed on overflow/send failure rather than silently dropping a button-up edge.
- Focused tests use fake Win32/provider adapters. Native Windows output and real controller/game compatibility are unverified.
- Detailed source record: [`S4-WINDOWS-INPUT-IMPLEMENTATION.md`](S4-WINDOWS-INPUT-IMPLEMENTATION.md).

### 4.5 Earlier infrastructure and release repairs

- Added `ws` as a host runtime dependency and included runtime dependency staging for packaged builds.
- Corrected failed signaling startup cleanup so a failed start releases resources and can be retried.
- Made overlapping signaling starts share one in-flight startup; timed-out pairing waiters are removed.
- Added release manifest creation/signing helpers, update scripts and isolated package staging.
- Removed fabricated GPU/RTT values from the UI; unavailable metrics are reported as unavailable rather than invented.
- Refreshed UI snapshots and source-integrity manifests after renderer/source changes.

---

## 5. Current audit and verification evidence

The following checks were independently rerun from the delivered ZIP on 6 December 2026.

| Check | Result | What it proves | What it does not prove |
|---|---:|---|---|
| Full Node test files | **221 total; 212 pass, 0 fail, 9 skip** | Current compiled test artifacts pass in the sandbox | Not a pnpm build or device test |
| Desktop UI regression tests | **22/22 pass** | Current controls, shell, brand and desktop renderer contracts | Not a built Electron window |
| Part 3 / 4 / 5 / 6 / 7 / 8 static verifiers | **13/13 · 10/10 · 14/14 · 10/10 · 11/11 · 10/10** | Source contracts for library, streaming, networking, Android/input, connection architecture and release | Not runtime acceptance |
| S4 focused input tests | **27/27 pass** | Mappings, serialization, failure handling and release behavior with injected adapters | Not actual Win32 `SendInput` or driver behavior |
| Phase 0 structural preflight | **Pass** | Required files/configuration, source manifest, renderer syntax/assets | Not Electron/Windows/Android runtime |
| Current-source audit | **301/301 hashes; 34 UI files** | Manifest and UI snapshot match current source | Not a dependency build |
| S4 static verifier | **14/14 pass** | Expected native adapter/provider boundary and test coverage exist | Not a real driver |
| Runtime-truth verifier | **7/7 pass** | Renderer avoids selected fabricated states and uses service-backed controls | Not full UI acceptance |
| Integration Stage 5 verifier | **12/12 pass** | Expected integration modules and test-plan files exist | Not cross-network streaming |
| Final release static audit | **9/9 pass** | Selected release/security source checks | Not signing or update acceptance |
| Roadmap consistency verifier | **Pass** | One authoritative roadmap, no duplicate live-status files, diagnostic list consistent | Not runtime acceptance |
| ZIP integrity | **Pass** | Archive CRC/structure valid | Not that every application dependency is installed |

### Skipped tests

- **6 WSS/network tests:** `ws` is declared in `apps/host/package.json`, but it is not installed in this review environment. Those tests skip rather than fail. They must run after a successful frozen dependency install.
- **3 installer BAT tests:** intentionally deferred because the package is being reviewed in a non-Windows environment. Run the Windows installer checks during Stage 12.

### Environment limits during this audit

- Available: Node.js `22.16.0`, Java `21`.
- Not available: pnpm `10.17.1`, Gradle, Android SDK, `adb`, Windows runtime, Koffi's Windows execution environment, and the native `node-datachannel` binary execution environment.
- A global TypeScript `5.8.3` is present, but the project pins TypeScript `5.9.2`; it is not used as a substitute for the pinned build.
- The Node suite was executed directly with Node against the ZIP's current `dist` output after temporarily recreating the expected `@forge/shared` workspace link. That temporary link was removed before packaging. This does not replace `pnpm install --frozen-lockfile`, `pnpm typecheck`, or `pnpm build`.

---

## 6. Remaining problems, risks and recommendations

### P0 — finish S4 safely

1. **Virtual gamepad provider is absent.** The project has a normalized XUSB report and adapter seam, but no supported signed Windows driver/provider is selected or included. Do not ship an unsigned, retired or experimental driver as a production dependency.
2. **Driver candidate requires a separate proof-of-concept.** The previous research rejected ViGEmBus as a new dependency because its upstream repository is retired. `libvirtualhid` was identified as a candidate to evaluate, but it is a prerelease and its Windows driver has a machine-license model. Confirm current release state, license, OS support, signing, installation/update model and failure/reconnect behavior before adopting it. No adapter is approved yet.
3. **Native Windows output is untested.** Verify `SendInput`, held-key release, mouse coordinates, wheel/buttons, disconnect cleanup and target-game compatibility on Windows. Respect Windows integrity/UIPI restrictions; do not attempt to bypass them.

### P1 — networking and streaming

4. **ICE server list is empty.** `main.ts` currently creates the WebRTC transport with `iceServers: []`. Same-LAN candidates are the current intended test. S5 must add configurable STUN/TURN, credential handling, candidate-pair diagnostics and relay testing.
5. **Real `node-datachannel` is untested.** Confirm the prebuilt native Windows binary installs, loads from the packaged application, negotiates H.264/Opus and recovers from network loss.
6. **FFmpeg is not accepted on hardware.** Verify the binary distribution path, capture APIs, encoder availability/fallback, audio, target frame rate, latency and a one-hour soak.
7. **GPU and RTT telemetry need real sources.** Do not put example or invented values into the Performance page; show “Not reported” until a measurement source returns data.

### P1 — Android build and receiver

8. **No Gradle wrapper is included.** The Android project has Kotlin/Gradle build files but no `gradlew`, `gradlew.bat`, wrapper JAR or wrapper properties. A working wrapper cannot be fabricated without the official wrapper JAR; it was not added in this environment because Gradle and network download access were unavailable. Until the wrapper is added and verified, use a locally installed compatible Gradle (AGP `8.7.3`, JDK 17 toolchain) and capture the exact build output.
9. **No Android SDK/device verification.** Build with Android SDK Platform 35, install on a phone, and verify Keystore persistence, certificate pinning, pairing, SDP/ICE, audio/video playback, touch controls, app background/foreground and Wi-Fi reconnect.
10. **Sender failure is fail-closed by design.** Validate that queue overflow or send failure terminates the session and that host-side channel-close handling releases all inputs on a real device.

### P2 — UI and release readiness

11. **Remote Play screen:** static hero copy/illustration should become a live session card showing state, bitrate and latency from real session/telemetry sources. Fix host-label wrapping at narrow widths.
12. **Home and Library:** pick/assign artwork when games are added; replace remaining demo-style empty states with honest, useful states.
13. **Performance screen:** GPU and RTT cards remain empty until a real telemetry source is connected.
14. **Release operations:** configure production update endpoint and public verification key; run signing, update, rollback, installer, portable package and clean-machine checks on Windows.
15. **CI is not complete.** Add a workflow for pinned Node/pnpm, frozen install, typecheck, build, tests, source verifiers and Android compilation where the required SDK is available.

---

## 7. Next work queue

Work one milestone at a time. Current next task is S4 closure; S5 should not begin until S4's acceptance criteria have real Windows evidence.

### S4 closure plan

| Order | Task | Evidence required |
|---:|---|---|
| 1 | Evaluate a candidate signed virtual-gamepad provider in an isolated Windows proof-of-concept | Candidate/version, supported OS, license, driver-signature verification and clean install/uninstall record |
| 2 | Implement a thin `forge-gamepad-provider` adapter only after candidate approval | Provider module tests plus real device enumeration and neutral report |
| 3 | Verify controller reports | Button, D-pad, triggers and both sticks reach Windows test tooling and a supported game |
| 4 | Verify keyboard/mouse and release behavior | Real app test, held-input release on session disconnect/app quit, negative/error test |
| 5 | Package and retest | Koffi and provider dependencies correctly packaged/unpacked; clean-machine smoke test |

### S5 work queue

- Add typed ICE configuration (STUN/TURN URLs, username/credential, safe defaults and validation).
- Feed measured RTT and selected ICE candidate-pair information into session state/telemetry.
- Add GPU telemetry adapter with honest unavailable states on unsupported hardware.
- Verify FFmpeg bundling and the selected capture/encoder strategy.
- Add CI workflow for frozen install, typecheck, build, tests and static verifiers.

### S6 work queue

- Build a live Remote Play session card from actual session state and measured bitrate/latency.
- Add artwork selection during Add Game and ensure saved artwork persists.
- Fix narrow-width host label and responsive controls/layout.
- Replace demo-style Library cards and empty states with clear real data or “Not reported” states.
- Capture browser-harness screenshots at desktop and narrow widths.

---

## 8. Stage 12 — final PC and phone acceptance checklist

Run these steps in order. Stop at the first failure and keep the complete terminal/log output. Do not mark an item passed because its source or mock test exists.

1. **Pinned Windows build:** on Windows 10/11 with Node 22 and pnpm 10.17.1 run `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm build`, and `pnpm test`. Confirm `node-datachannel` installs its prebuilt Windows binary.
2. **Desktop runtime:** run `pnpm dev:host`; launch, close and relaunch. Confirm the host name is the actual PC name and Performance shows only measured values.
3. **Packaged runtime:** run `BUILD_FORGE.bat`; confirm installer and portable EXE exist. Inspect `release\windows\win-unpacked\resources\app.asar` and verify native dependencies are unpacked where required (`node-datachannel`, Koffi and runtime DLLs).
4. **Capture and audio:** run the documented FFmpeg manual capture command, then the app's own capture. Verify video, audio, target FPS and encoder fallback.
5. **Game library:** add at least one real installed game, restart FORGE, confirm it persists, then launch it from the library.
6. **Android build:** install/use compatible Gradle 8.9+ or add and verify the official Gradle wrapper; run `assembleDebug`, install the APK and collect `adb logcat`. Confirm there are no Android resource/Kotlin/API errors.
7. **Pair and stream:** pair the phone using the real PIN and pinned host certificate; start a session. Confirm host logs include `session_offer_sent` and `session_capture_started`. Test Wi-Fi loss and reconnect.
8. **Input:** verify touch, keyboard mapping and virtual gamepad reach a real test game. Disconnect mid-input and confirm all held controls are released.
9. **Soak and release:** run a one-hour session, check resource/latency stability, then test installer on a clean Windows machine, signing, update and rollback paths.

### Acceptance record template

For each step record: date/time, PC model/Windows version, Node/pnpm/Gradle/Android SDK versions, FORGE ZIP checksum, exact command, PASS/FAIL, first error line, relevant log/screenshot, and tester notes. Keep secrets, private signing keys, PINs and identity credentials out of the record.

---

## 9. UI gaps (planned S5/S6 work)

| Screen | Current gap | Planned stage |
|---|---|---|
| Home | Some library cards use a letter tile when artwork is absent | S6: artwork picker during game add |
| Remote Play | Hero text/illustration are static; host label wraps narrowly | S6: live session card and responsive fix |
| Performance | GPU and RTT cards can be empty because no source is wired | S5: actual telemetry source |
| Library | Some states still look demo-like | S6: real data-driven empty and populated states |
| Controls | Virtual controller requires a supported provider; fallback is labelled | S4: real provider and device test |

---

## 10. Development and verification commands

From the project root on a supported Windows development machine:

```powershell
corepack pnpm --version
pnpm install --frozen-lockfile
pnpm typecheck
pnpm build
pnpm test
pnpm verify:phase0
pnpm verify:current
pnpm verify:input:s4
pnpm verify:runtime-truth
pnpm verify:part8
pnpm verify:final-release
pnpm verify:roadmap
```

Convenience scripts:

- `START_FORGE.bat` — frozen dependency installation, workspace build, Electron launch.
- `PREVIEW_FORGE.bat` — browser-only renderer preview; not an Electron/native integration test.
- `CHECK_FORGE.bat` — source diagnostics, focused UI tests, S4 input checks, runtime-truth, integration and release checks, integrity and preflight.
- `BUILD_FORGE.bat` — compile and package Windows installer plus portable executable.

Android project currently has no checked-in Gradle wrapper. Until that is added and verified, use a compatible local Gradle installation plus Android SDK/JDK and capture the build output.

---

## 11. Historical progress and decisions

This is a short chronology, not a second active roadmap. The current status is always the milestone board in Section 3.

| Delivery | Weighted estimate then | Main changes recorded at that time |
|---|---:|---|
| v0_1_3 | about 55% | Signaling server/certificate generator and real host name; PC/phone proof remained 0% |
| v0_1_4 | about 58% | Signaling wired into Electron, real pairing screen, one-time PIN, device list and revoke |
| v0_1_5 | 56.1% re-score | Archive/build audit; fixed runtime `ws` staging, failed-start cleanup, overlapping starts, Android resources/Kotlin issues and pairing waiter leak |
| v0_1_6 | 56.4% | Removed fabricated GPU/CPU marketing data; Performance uses measured host readings; signaling/network core hardened |
| v0_1_7 | about 61% | Host WebRTC offer/session service and `node-datachannel` transport source; session-bound capture lifecycle |
| v0_1_8 | 59.56% re-score | Release helpers recreated after archive omission; CaptureEngine generation races and semantic-version/update validation fixed |
| v0_1_9 | 64.8% | Android S3 signaling source: Keystore identity, pinned WSS, pairing, signed SDP/ICE, reconnect and playback/input hookup |
| v0_1_10 | 64.8% | S3 signaling failure recovery, safe sequence/timestamp validation and session cleanup hardening |
| v0_1_11 | 66.3% | Koffi/Win32 keyboard/mouse source, XUSB report mapper, optional gamepad provider seam and keyboard fallback |
| v0_1_12 | 66.3% | Ordered input processing, serialized gamepad writes, drain-before-reset, Android D-pad/multitouch corrections and fail-closed queue overflow |

The historic percentages are snapshots from successive source reviews and are not all strictly comparable: v0_1_5 and v0_1_8 were corrective re-scores of earlier optimistic estimates. The current estimate is the area-weighted 66.3% in Section 2. Real-PC/phone verification remained 0% throughout this chronology.

The 6 December current re-audit reran the full Node suite and source/release verifiers from the delivered ZIP. It also found that `CHECK_FORGE.bat` did not include the newest S4/runtime/integration/final-release checks; the diagnostics script now includes them and has a separate consistency verifier.

---

## 12. Milestone count and exit rule

There are **4 major roadmap milestones still open**:

1. Finish S4 — supported signed virtual-gamepad provider and real Windows input verification.
2. S5 — ICE/TURN, measured telemetry, FFmpeg packaging and CI.
3. S6 — live session UI, artwork picker and responsive polish.
4. Stage 12 — final Windows/Android/device/installer acceptance.

After S4 is accepted, **3 major milestones remain** (S5, S6 and Stage 12). Stage 12 has **9 ordered substeps**, listed above; those are not nine separate major milestones.

Do not mark FORGE production-ready until Stage 12 passes and release signing/update paths have been verified on a clean machine.
