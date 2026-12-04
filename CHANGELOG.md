# Changelog

All notable changes to the corpus are recorded here. The format follows
[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Consumers pin
corpus commits by full SHA; schema changes that alter record shape bump the
affected schema's `schema_version`.

## Unreleased

- Record Alpha 2 cleanup 3 virtual host results for Wii retail-descriptor consumers, generic USB binding, and Steam DualSense motion.
- Record native UHID audio continuity, Real USB Samples acceptance and directional p99, and the DualSense confirming rerun with measured UHID marker loss (virtualgamepad #143 and #145).

- Correct missing word/number boundaries in claim, experiment and source prose (for example "output 0x86", "byte 2 bits 0-7" and "service 2 seconds"); identifiers, numeric values and evidence qualifications unchanged.

- Pin DualShock 4 lightbar inventory, USB 0x05 and Bluetooth 0x11 blink fields (centiseconds, valid_flag0 0x04) and consumer default colours from Linux and SDL; source only, no physical run (virtualgamepad #287).

- Capture and compare the retail Wii Remote Plus RVL-036 descriptor for the RVL-CNT-01 Bluetooth identity over SDP and bound hidraw.

- Pin Linux v6.11/v6.12/v7.3 source-only USB gadget HID and UAC composite evidence: GET_REPORT ioctl scope, configurable UAC1/UAC2 controls, configfs limits and dummy_hcd's missing isochronous transfers; preserve unverified per-family matching and not-run host checks.
- Document source-only DualSense UAC1 mixer/jack association and remaining terminal/rate gaps, and retain unknown physical USB audio details for DualShock 4 and Xbox 360; pin Linux USB-audio quirk/mixer tables, with no host or hardware run.
- Record Alpha 2 normal-profile 0xae selector/length decisions and an owner-authorized physical selector-1 shape comparison: the virtual codec rejects the short form accepted by the physical unit; no identity values or raw buffers published.

- Document four source-only DualSense Bluetooth-bus UHID consumer gaps (mode selection, seeded CRC, probe features and shifted input/output fields); physical descriptor and host acceptance stay unknown (#154/#365).

- Document eight Switch Pro Bluetooth-bus UHID source gaps for consumer initialization, report modes, reply coverage and unknown physical descriptor/NFC behavior; no host or hardware run.
- Pin DS4 Bluetooth-bus UHID consumer input, output, calibration and identity requirements from Linux/SDL; preserve unknown physical descriptor and device behavior (p9b, no host run).

- Pin SDL DualSense trigger demo effects and independent update bits; 0x01/0x06 parameter semantics remain unknown, source-only and no physical run.

- Add source-only Switch Pro HD rumble absolute and compressed sample layouts, compatibility-model units and state-dependent command semantics; no host or physical run.
- Pin the Wii speaker compatibility-model ADPCM arithmetic, PCM widening, decode gates and state lifetime; preserve physical reset, activation and ACK unknowns (source only, no host or physical run).
- Add source-only Xbox Series Bluetooth rumble mask, magnitude and timing semantics and DS4 USB/Bluetooth rumble flag and field offsets; no physical run (virtualgamepad #365).

- Enforce an experiment reference for measured transport tags except unknown device gaps and the six explicitly approved exceptions; relabel the documentary Puck cadence claim to `source_only` (#147).

- Apply the owner decision to the final ten #147 claims: link three historical DualSense physical-summary experiments and two existing Puck receiver experiments, keep the compatibility PID 1142 attribution unresolved, and relabel six documentary consumer or compatibility claims without claiming new physical validation. No validator rule added.

- Correct transport applicability for 36 older source-derived consumer claims; document that gap claims and device-implementation sources may name their transport; leave 10 claims for owner review (#147).

- Correct the transport applicability of 35 source-derived or unmeasured claims from the 2026-11-11 research round; preserve source transport in scope and leave older claims unchanged (#147).

- Add the Logitech DJ / Unifying receiver pattern registry entry and re-file the four #135 consumer claims without changing evidence strength, provenance or physical-measurement limits.

- Add twelve source-only Wii Plus/external and nested MotionPlus consumer predictions; #52 physical experiments not run, no two-gyro acceptance.

- Add nine source-only Wii Remote speaker-consumer claims: pinned libogc WPAD and CWiid report/register, ADPCM, pacing and ACK/status paths, with non-originator boundaries and physical unknowns; no host or hardware tests.

- Add source-only Xbox 360 Wireless Receiver xpad v7.3-rc1 and SDL Linux lifecycle research: slot presence, evdev recreation, per-interface feedback and USB-level realization requirements; no host or hardware run.
- Pin an externally reported physical DualShock 4 v2 USB feature 0x12 read and its source code; advance only the scoped device-layout claim while retaining other DS4 gaps as unknown or conflicted (source-only review; no agent hardware test).

- Add six source-only Joy-Con (L) protocol and consumer claims for left-half identity, button bits, kernel evdev stick/IMU normalization and SDL3 sideways/vertical presentation; no hardware or host tests.

- Add published GameCube USB adapter descriptor and bInterval evidence, explicitly preserve conflicting EP0 sizes and HID-model limits, and distinguish WaveBird status consumer policies; source-only, no physical or host tests.

- Record the D9 virtual Steam Controller 2026 kernel evdev run from virtualgamepad #304 (mode-switch gate, per-control decoding and ABS ioctl attributes for UHID and reduced uinput) as a virtual-host experiment with consumer claims.

- Document source-only Puck receiver slot presence, attach/detach, SDL status 0x46/0x79, kernel native node recreation, per-slot output/lizard, and teardown against ADR-0022; physical and host validation remain unrun.

- Add pinned DualSense LED consumer mappings: mute pulse and player instant semantics become source-supported while conflicting brightness 0–2 versus 1–3 remains unresolved; no hardware or host tests.

- Record a reviewed physical Xbox Series Bluetooth descriptor, wired xpad
  input/reconnect fixtures, bounded xone headset duplex, and separate Linux
  UHID/xpadneo consumer observations. Add descriptor structural review
  without promoting universal firmware or motor-actuation claims.

- Extend Xbox Series Bluetooth consumer research with an xpadneo deep dive and correct the Share mapping to keyboard KEY_F12; document multi-node evdev topology, Guide modifier, udev hidraw restrictions, FF initialization, UHID request/replies and firmware/quirk limits.

- Close source-only Xbox 360 xpad LED creation and SDL 3.2.0 Linux HIDAPI-versus-evdev default routing questions with three conditional consumer claims and four pinned, hashed SDL source files; no host or hardware acceptance claimed.

- Record Xbox Series Bluetooth-bus UHID consumer gaps against pinned Linux hid-microsoft, xpadneo and existing SDL/BlueZ: descriptor/firmware applicability, driver binding, post-driver identity, Guide/Share/battery and independent-versus-derived trigger rumble; no device or virtual acceptance claimed.

- Record pinned out-of-tree xone as Xbox Series wired GIP and Xbox Wireless Adapter consumer evidence: source-scoped startup, ACK/chunking, evdev comparison, main-only Linux FF, conditional headset ALSA, and receiver client lifecycle; retain device-side unknowns and not-run physical tests.

- Add pinned Linux Switch Pro USB report-cadence context and a Switch 2 Pro-emulator colour-SPI consumer observation with overlap regression, preserving original Linux/SDL unknowns and physical validation limits.

- Pin Linux v7.3, SDL Triton, BlueZ HOGP/UHID/GATT/ATT transport framing and Valve public Linux rules for Steam Controller 2026 BLE; record source-only consumer claims, bounded codec/identity implications and an owner-only physical/scratch validation plan.

- Record pinned SDL, PipeWire/WirePlumber, udev, ALSA UCM and Wine/Proton consumer-audio association boundaries, preserving Steam and UHID-sidecar auto-discovery as unknown.

- Expand source-only Xbox Wireless Adapter xone client lifecycle research (association, fresh evdev instances, slot reuse, output, teardown, SDL and Linux v7.3 boundaries) against ADR-0022; no host or hardware runs.

- Record the source-only Switch Pro NFC/MCU report-path scope gap, distinguishing a potential wireless-native feature from Nintendo-documented wired NFC restrictions; no hardware test or implementation change.

- Record the Linux hid-nintendo Switch Pro HOME-button light (subcommand 0x38) as a consumer gap, with a ranked Switch Pro gap brief.

- Compare Puck, Xbox 360, Xbox Wireless Adapter, Sony DS4 dongle and Logitech DJ receiver lifecycles against ADR-0022; record DS4 retained-node and DJ link-loss/unpair and shared-interface failure distinctions (source-only, no host or hardware test).

- Record pinned SDL, PipeWire/WirePlumber, udev, ALSA UCM and Wine/Proton consumer-audio association boundaries, preserving Steam and UHID-sidecar auto-discovery as unknown.

- Record the stock Xbox Series xpad evdev shape with a synthetic capability fixture and pinned memoryless force-feedback evidence.

- Document pinned Linux v7.3 DualSense Edge Fn/paddle evdev codes, USB/Bluetooth report paths, shared outputs, SDL comparison and a source-only post-Alpha 2 realization plan; preserve device and host unknowns.

- Record the byte order SDL uses to decode the Switch Pro USB status address.

- Record the Wii MotionPlus cached-mode gate and open-time response races in local logging-only SDL 3.2.10 and 3.4.20 builds across Original and TR virtual host arms.

- Add a source-only Wii U Pro starter registry, pinned Linux/SDL/Cemu consumer claims, separate L0 ledger and proposed (not-run) Bluetooth-bus UHID qualification; no host or physical acceptance.

- Register the Switch 2 GameCube USB controller with source-only SDL/Linux protocol records and a not-run physical capture plan.

- Record owner-guided wired lizard desktop mappings, reconnect setup, normal SDL transitions and bounded pad scaling.

- Add post-Alpha 2 Switch 2 GameCube source-only starter decision brief and L0 ledger: recommend a playable uinput mapping before experimental USB-level bulk realization, cross-reference ten existing claims without promoting hardware evidence.

- Correct D9 #106 claim prose spacing; audit #105 without changing its statements, preserving all numeric tokens and
  evidence meaning. Missing boundaries were present in manually authored claim
  strings, not introduced by the packet reducer, JSON serialization or Markdown
  reflow. Audit the final serialized prose and applicability text as part of the
  contribution checklist so exporters cannot silently preserve this authoring
  mistake.

- Record supervised D9 MIDI-to-haptics and PCM playback through pinned upstream players, exact padded/short framing, configuration feedback, generated waveform correspondence and qualitative audibility limits.

- Add Xbox Elite Series 2 post-Alpha 2 source-only starter research: pinned xpad/SDL/xpadneo paddle and profile consumer evidence, explicit USB/Bluetooth gaps, Elite registry and a uinput-first proposal; no host or hardware validation.

- Clarify wired Steam Controller raw-HID versus physical HIDINPUT mouse/keyboard coexistence, separate Puck-path restoration latency from a stock watchdog measurement, and distinguish Steam discovery, managed activation and virtual output in the D9 matrix/checklist.

- Record labelled D9 wired native inputs, configuration-dependent pad/stick lockout, SDL-enabled motion, Steam Ping and separate brief rumble channels; retain selected non-identifying payloads and operator caveats.
- Research Steam Controller 2026 lizard firmware, kernel native/raw handoff, SDL HIDAPI arbitration and Steam virtual-device routing; add evidence-labeled visibility matrix and owner-only D9 observation checklist (source-only; no retail watchdog claim).

- Register Xbox One as a post-Alpha 2 standalone-family candidate, with pinned Linux xpad, hid-microsoft and SDL consumer findings on USB revision IDs, Share-free evdev, Bluetooth model 1708 variants and firmware-specific SDL decoding; source-only, no host or hardware tests.

- Record D9 wired Steam Controller 2026 kernel/Steam feature exchanges, model attribute values and accepted setting writes; add opt-in model-field reduction while preserving serial/identifier withholding. Review follow-up corrects the three ED lengths, records only the safe one-byte value and serial character classes, and withholds all opaque tails.

- Survey GameCube adapter consumers, per-port uinput compatibility decisions and source-only libusb/udev grants for #258.

- Add post-Alpha 2 Switch 2 Pro kernel-tag and pinned SDL source-only consumer research, an evdev-first realization decision, and unresolved USB composite, Bluetooth and physical-host validation gates.

- Source-pin out-of-tree and user-space GameCube USB adapter bridges, Android USB manager and emulator backends; record source-only evdev and USB gaps.

- Document Joy-Con (R) source-only NFC/IR MCU state, NFC polling/read/write flow and IR register/image fragment policy; five scoped claims, no tag contents or host tests.

- Register Xbox Elite Series 1 and its source-only post-Alpha 2 starter: pinned Linux v7.3 xpad USB/paddle behavior, SDL consumer mappings, evdev-first realization decision and explicit untested transport/physical limits.

- Add Joy-Con single/pair consumer survey, SDL2 2.30.12 open and pair differences, kernel v5.16 history and compat/faithful identity decisions; five source-only claims, no host measurements.

- Research Joy-Con L/R Bluetooth-bus kernel and SDL3 open paths, USB Charging Grip probe, and steam-devices/joycond permissions for #258; nine source-only consumer claims, no host tests.

- Register Switch 2 Joy-Con 2 left/right family, source-only Linux and SDL USB consumer evidence, the per-half uinput-first decision and explicit Bluetooth/mouse/physical gaps for post-Alpha 2 #362; no host or hardware testing.

- Add Switch 1 Joy-Con source-only L/R device ledger (A1–A7), nine A1–A7 claims and an independently pinned joycontrol/nxbt emulator comparison (three G claims); no hardware or host tests.

- Pin the wired Steam Controller 2026 gamepad and sensor evdev capability shapes from Linux v7.3-rc1; these are consumer source claims, not observed virtual-device events.

- Document seven source-only early integrated Wii Remote Plus 0306 revision claims distinguishing Linux gen10 MotionPlus polling, xwiimote gen15 terminology and native consumer inactive-ID paths; no host or hardware validation.

- Add Switch 1 Joy-Con registry IDs (family, left, right) and a source-only survey of how hid-nintendo, joycond and SDL3 present single halves and pairs; four consumer claims, no device-protocol or host evidence.

- Register the GameCube USB adapter (WUP-028) and add a source-only survey: pinned SDL, Dolphin and Linux sources, corroborated report/init/rumble claims, single-lineage power and brake claims, and the finding that both native consumers need a USB-level device rather than hidraw. No physical or host evidence claimed.

- Record the D9 x86-64 Steam UHID host probe: separate SDL/Steam phases, corrected raw feature types and reply framing, verified node access and cleanup; preserve negative discovery and unknown delivery evidence.

- Add a source-only direct-wired Steam Controller 2026 physical-capture plan, bounded USBmon sessions and a fail-closed review-only transfer reducer with tests; no physical or virtual-host execution claimed.
- Extend the Steam capture plan for an owner-reported transient USB bootloader, paired bare-metal/VM pre-attach enumeration, passive host-command discrimination, version markers per session, and the already merged S3 physical descriptor evidence; no extra hardware observation claimed.

- Capture fresh direct-wired Steam Controller 2026 report descriptor and reduced USB configuration; record physical report declarations, the SDL-only 0x47 deployment mismatch and feature-2 declaration versus unknown wired exchange. No field semantics, consumer acceptance or output effects promoted.

- Add iczero Steam 2026 streaming, feedback, periodic-status and feature research leads plus two July-capture review follow-ups; preserve single-lineage/source-only evidence limits.

- Ingest sanitized July–August 2026 direct/Puck Steam Controller input campaigns, descriptor shapes and historical encoder as provenance-limited research leads; narrow physical gaps without inventing packet fixtures or physical validation.

- Record W9i independent fresh Tr default/external-style native Dolphin runs:
  consumer pre-map FE byte 00, bounded decoded gyro/stick, exact calibration
  and zero native post-map reinitialisation. Close the retained-mode sampling
  gap without physical, whole-controller or release promotion.

- Record W9h kernel-bound Plus regression, isolated Original Nunchuk copy-off
  calibration gate, Original Classic mode 07 and separate Plus default/external
  ID native Dolphin passes. Preserve decoded UI versus raw data, preliminary
  sampling limits, synthetic caller provenance and generic-binding release gate.

- CI: harden-runner uses `audit` instead of `block` on the macOS and Windows
  policy-check legs; its pre-step ignores the step-level `if` and block mode
  broke Windows DNS and revocation lookups (anderstvoss/virtualgamepad#260).
  Linux jobs stay in `block`.

- Document MotionPlus activation/deactivation 0x20 status transitions, Dolphin
  emulator versus documented device evidence, conditional F6 and Linux/SDL/
  Cemu/wiiuse/xwiimote re-probes. Rank creation-time compat, retain W9f
  reporting distinction and defer physical comparison to #52.
- CI: bump `step-security/harden-runner` to v2.22.3, which fixes block mode
  dropping allowed connections on GitHub-hosted Linux runners (the cause of
  stuck CodeQL jobs, anderstvoss/virtualgamepad#260). Egress policy stays `block`.

- Record W9g kernel-first gyro regressions and generic-bound native Dolphin
  MP+Nunchuk decoding with the activation re-attach compat edge. Isolate the
  edge-off reporting pause and F6-off calibration gate; keep raw frames separate
  from the UI oracle, and preserve #258 release and physical-fidelity limits.

- Record W9f counted stimulus: sustained commits, no post-map MP+Nunchuk
  data without a new report-mode request, and a passing MP-only gyro control.
  Separate pre-map frames and producer/consumer rate denominators; no model fix.
- Record Plus P1 kernel/xwiimote gyro, SDL 3.2.10 gyro limits and bound
  Dolphin MP-only UI observations, all scoped to Tr with default built-in ID.
  Keep absent kernel ID logging and physical/status limits explicit.

- Record the W9e owner-window generic-binding retry: MP and child calibration
  transport succeeds, MP+Nunchuk changing decoded motion remains unestablished,
  the MP-only gyro control passes, and loss of kernel Wii input/xwiimote access
  is observed. Preserve the earlier bind refusal and the release policy gate.

- Separate device and consumer evidence with an optional `evidence_role` claim marker, independent status columns and transport categories, and validator regression coverage. Historical consumer-only claims are being reclassified without changing their provenance or evidence strength.
- Record the W9e per-device hid-generic bind refusal, verified wiimote restoration
  and cleanup; pin version-matched stable HID source, preserving both Dolphin
  arms and the kernel-node trade-off as unmeasured.

- Extend Steam C6 wired research with six distinct-field synthetic haptic fixtures, offset-level assertions, SDL and Linux consumer timing assumptions, and kernel mid-session lizard/hidraw ownership claims; physical timing and replies remain unverified.

- Record four W9 compat controls: bound-kernel MP+Nunchuk on/off stops at F6,
  MP-only native Dolphin mapped gyro, and fresh kernel evdev axis delivery.
  Separate native from combined output, preserve missing-node/pilot limits,
  and do not promote unreached mirrors or calibration copies.

- Pin the W9 owner-selected fixed F7 value 0x02 as compat, paraphrasing the
  Dolphin enum, activation/update path and hardware-description comment. Keep
  challenge data at 0x50 refused and distinguish policy from physical readback.

- Diagnose W8 Cemu setup order: distinguish MP status/report-mode polling from
  MP+Nunchuk IR reconfiguration after successful replies. Preserve missing
  timestamp/internal-state limits; do not invent an ACK timeout or model fix.

- Add two clean W8 Cemu imported-resource comparisons after the browser holder
  closes. All 18 MP+Nunchuk calibration reads succeed, including 17 Nunchuk
  payload matches; decoded motion remains unobserved. Preserve coexistence arms
  and distinguish transport delivery from application interpretation.

- Add four post-merge W8 imported-block consumer arm sets: changing native
  Dolphin MP mapping indicators, the MP+Nunchuk F6 identity boundary, and Cemu
  coexistence limits. Keep clean no-holder and decoded-state unknowns explicit;
  retain the factory, physical, rate, audio and game acceptance gaps.

- Record seven bounded W8 caller-image Cemu and native Dolphin baseline arms.
  Separate successful base EEPROM reads, Nunchuk extension calibration error 7,
  native discovery and the speaker-mute ACK boundary from unobserved decoded
  motion. Retain raw artifacts privately and preserve the physical evidence gap.

- Fix W7 Cemu test imports when corpus discovery runs from a parent or unrelated working directory. Load the original reducer by a path relative to the test file and add an external-directory regression. Evidence records and runtime helpers are unchanged.

- Correct the incomplete W7 Cemu availability lookup with an installed ARM64 AppImage native-Wiimote run: four holder/profile comparisons and byte-capture repeats, native register attribution and calibration error 8 with the default empty caller EEPROM. Raw transport works; decoded gyro remains unobserved. Add reduced evidence, original trace reducer/guard and deterministic boundary tests; retain prior records unchanged.

- Record W7 independent Wii consumers: bounded libxwiimote gyro/normalization and evtest passes, RetroArch UHID/uinput generic controls with version-specific sensor limitations, ARM64 Cemu availability blocker and unresolved Dolphin direct-scanner checkpoint. Add original owned-device probes and reduced semantic evidence; preserve survey and physical claims.

- Research Wii Remote in-band speaker for post-alpha planning: pin Dolphin real-Wiimote forwarding/pacing, emulated speaker control/registers, signed PCM/Yamaha ADPCM decoder and rate, plus Linux hid-wiimote consumer exclusion. Cross-reference the three existing WiiBrew claims, record Dolphin/WiiBrew ADPCM volume-range discrepancy and maintain an explicitly not-run physical lab plan. No wii-* claims edited, no implementation, no physical promotion.

- Document source-scoped controller audio exclusions: xpad Xbox 360 no headset PCM path, Xbox Series xpad explicitly disabling GIP audio interface, Nintendo/SDL Switch Pro rumble distinct from audio, and Steam Controller 2026 audio endpoint unknown. No claims about physical absence and no existing SC2 gap record changes.

- Add pinned Sony audio consumer research: DualSense HID route/levels/mute/preamp fields and USB/BT framing, ALSA UCM routing, maintainer-documented physical UAC1 and headphone/grip observations, DS4 SDL/kernel distinctions, explicit unanswered Bluetooth/DS4 audio questions, and the kernel's USB jack-detect driven routing. No controller implementation or physical-status promotion.

- Add W5 unchanged-model MotionPlus gyro diagnosis: verified active packet decoding/pass-through and kernel ABS gyro delivery before fresh SDL holder/control comparisons. Retain zero SDL gyro and disconnects, actor/readback ambiguity and private-mode instrumentation limits. Add original probes, semantic evidence reducers and deterministic tests; no prior records or protocol model changes.

- Add pinned W4 SDL consumer-source no-reattach claims for3.2.10, latest3.4.18 and main; correct the MotionPlus-active downstream-change disconnect distinction. Record five60-second fixed-extension claim-held runs, selected controls/acceleration and LED intent; retain blocked zero gyro in both MotionPlus profiles. Add original probes and evidence-boundary tests without protocol or historical-record changes.

- Record W3 unchanged-model SDL extension reinitialization diagnosis with timestamped virtual reports and explicit blocked sustained HIDAPI acceptance; attribute the W2 N1 global count delta to unrelated USB input entries while preserving its historical blocked status. Add original reproducible tracing tools and deterministic evidence tests; no claim promotion.

- Record W2 authored interim Game Pad descriptor, default SDL enumeration and bounded initial Wii HIDAPI claim with later disconnect, plus clean-head UHID N1/N4 timing; preserve N1 global input-count discrepancy and all historical evidence.

- Add separate human-granted W1 LED, SDL and Dolphin virtual-host follow-ups: LED intent succeeds, hidraw access succeeds, Wii HIDAPI/backend acceptance remains unobserved. Historical blocked records and all wii-gap claims remain unchanged.

- Clear repository-local Git environment in both hook wrappers so nested cache/fixture commands cannot mutate the active worktree; cover inherited hook context deterministically.

- Record W1 bounded Wii numeric delivery on UHID/uinput, battery/rumble observations and explicit SDL HIDAPI/Dolphin/LED permission blocks, with original reproducible probes; no physical promotion or wii-gap claim changes.

- Add reproducible hash-checked Wii consumer-shape extraction and a six-node synthetic evdev golden; record source extension register tails and pass-through packing without promoting physical calibration.

- Add C5 source-only report layout/error/camera/extension locators and explicitly synthetic neutral packets and functional HID framing; preserve retail descriptor, calibration and physical-evidence limits.

- Migrate pinned Steam kernel/OpenPuck identity,interface,report and lizard findings; retain historical1142/current1304 distinction and unmeasured cadence.
- Add Wii L0 pinned consumer/emulator ledger, separate original/early-Plus/TR revision scopes, source-derived evdev shape and explicit memory/encryption gaps.
- Add Xbox Series L0 source-only xpad/SDL ledger and linked observed-evdev artifact, preserving USB-GIP/Bluetooth/device-evidence separation.
- Record500 measured DualSense/Xbox360 uinput lifecycle samples with virtual-host-only format/validation, sanitized paths/time and explicit missing consumer measurements; no physical promotion.

### Added

- Added a source-backed wired Steam Controller 2026 (C6) report field map, conditional feature/settings exchange claims, synthetic input/output/GET fixtures, source discrepancies and strict fixture regression checks; no physical acceptance claimed.


- Pinned Steam Controller 2026 P0 consumer evidence: kernel introduction and
  v7.3-rc1 selection, SDL Triton direct/receiver filters, and provisional UHID
  feasibility. Live P1 and all physical observations remain unmeasured.
- Source-reviewed Steam Controller 2026/Puck earlier-research gap audit, with revision-pinned independent Triton sources and unresolved gap claim records; no physical or live acceptance claimed.

- `records/controller/` registry (schema `controller.schema.json`). Every
  claim's `applicability.controller` must name a registered controller, and
  each record links its tracking issue.
- `tools/status.py`, which prints each controller's evidence category (no
  evidence, evidence in progress, source evidence, physical evidence) overall
  and per transport.

### Changed

- Claim `applicability.transport` is a fixed vocabulary: `usb`, `bluetooth`,
  `receiver`, `source_only`, `not_measured`. Existing free-text transports
  became `source_only` with the original detail moved into `scope`; existing
  controller names became registry IDs. Record shape is unchanged, so
  `schema_version` stays 1.

### Changed

- Visibility gates removed from CI now that the repository is public: the
  policy matrix, dependency review, CodeQL and Scorecard run on every change,
  and the history guard fails on any personal commit email.

- Published as `controller-protocol-research`, a fresh repository started
  from a flat copy of the private `controller-protocol-corpus` `main` as a
  single first commit, with no earlier history; the private repository keeps
  its name.

### Added

- `tools/history_guard.py` and a `Disclosure checks` CI job: publication
  checks over every reachable file version and commit identity, including
  pull-request refs.

- Public-release hardening from the reference blueprint: committed git hooks,
  pre-commit policy (gitleaks, file hygiene, local-path/IP/credential
  blockers, ruff), CodeQL for Python and Actions workflows, OpenSSF Scorecard,
  dependency review, harden-runner egress allowlists, hash-locked pip installs,
  `scripts/deep-scan.sh`, and issue and PR templates.
- Publication guard, split licensing (CC-BY-4.0 data, AGPL-3.0-only tooling),
  SECURITY.md and CONTRIBUTING.md.

- C5: source-only native evdev conversion/no-clamp evidence; bounded virtual-host binding/swap/rumble/battery-presence and four timing runs. LED permission failures and missing consumer/physical cells remain explicit.
