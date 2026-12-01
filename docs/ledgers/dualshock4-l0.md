# DualShock 4 — L0 device protocol and consumer realization ledger (Package E)

**Scope:** source-only research, not a retail-device capture or support promotion. Each new claim explicitly sets `evidence_role`: community descriptions of device report shapes and compatibility implementations may support `device` claims at `source_supported` only; Linux/SDL/hid-sony paths are `consumer`. All new claims use transport `source_only` (physical USB, Bluetooth and wireless-adapter coverage remains unknown). No hardware tests or virtualgamepad edits were made. B's historical `ds4-vg-*` claims remain separate, unchanged and consumer-scoped.

## Sources and blocked primary pages

| Source ID | Pinned source / provenance | Evidence limit |
| --- | --- | --- |
| `audio-linux-hid-playstation` | Linux `4056b3c9d3c92ea45955641dbafeb9b960e146ef`, `drivers/hid/hid-playstation.c` | Current kernel/evdev consumer; not an observed DS4 firmware |
| `ds4-linux-hid-sony-v61` | Linux v6.1 commit `830b3c68c1fb1e9176028d02ef86f3cf76aa2476`, `drivers/hid/hid-sony.c`; SHA256 `297b84f9fb1093511590bbaf57f89119cdbf998ca3650099b045b5fb0204b88d` | Historical pre-hid-playstation consumer |
| `audio-sdl-ps4` | SDL `535d80badefc83c5c527ec5748f2a20d6a9310fe`, `src/joystick/hidapi/SDL_hidapi_ps4.c` | SDL3 consumer/host policy |
| `openpuck-ds4` | OpenPuck `29f4d1e8b85c0a7c19e0c8b977a1a56a2c42ea6d`, `mode_hidgyro.cpp` | Independently developed emulated-compatible device behavior, not retail evidence |
| `ds4-community-playstation-protocol` | noisyloop `game-research` `290e4a26eeed8a1f659150e23d527c39f46a3af3`, `docs/03-console-protocols/02-playstation.md` lines 13–42; SHA256 `61101df2bc188bcfbb52d882d52b5076318138553b94cc428d27b01577e05bcb` | Public secondary community summary; references Linux and PS4 Developer Wiki, not independently captured physical hardware |

**Source pending: fetch blocked.** The PS4 Developer Wiki DS4 pages were read through public search but could not be fetched as exact hashed bytes in the available file-access environment. They are **not** recorded as verified pinned sources and are **not** used to upgrade device claims:
- `https://www.psdevwiki.com/ps4/DS4-USB` — USB HID report descriptor, feature declarations, report IDs
- `https://www.psdevwiki.com/ps4/DS4-BT` — Bluetooth HIDP/feature `0x02/0x05/0xA3`, CRC and transport state

The owner/local agent can pull and hash those exact pages or a stable wiki revision. The pinned noisyloop summary is a *secondary* community `research_lead`, explicitly not a substitute for authenticated retail packet proof. Do not copy the wiki's sample bytes into public records until independently sanitized and approved.

## L0 protocol inventory

| Protocol area | Supported source description | Claim IDs | Measurement still missing |
| --- | --- | --- | --- |
| USB full input | ID `0x01`, 64 bytes. Common prefix: left/right sticks, face/hat/shoulder buttons, analog triggers; later signed 16-bit gyro and acceleration, timestamp, battery, touch history | `ds4-l0-device-usb01-input`, `ds4-l0-consumer-kernel-transport-parsers` | Physical USB sample/descriptor and revision differences |
| Bluetooth simple vs full | Minimal `0x01` (10 bytes) vs full `0x11` (78 bytes), 2-byte leading transport header, trailing CRC32; enhanced mode can follow calibration feature reads | `ds4-l0-device-bt01-11-input-modes`, `ds4-l0-consumer-sdl-enhanced-switch` | Bluetooth negotiation/CRC and pairing evidence |
| Output | USB `0x05` (32 bytes); Bluetooth `0x11` (78 bytes), rumble and lightbar controls, Bluetooth header/CRC | `ds4-l0-device-usb05-output`, `ds4-l0-device-bt11-output`, `ds4-l0-consumer-rumble-lightbar-output` | Physical response, intensity/LED calibration, error handling |
| Calibration | USB feature `0x02`/37, BT feature `0x05`/41 with CRC, accelerometer and gyro biases/scales | `ds4-l0-device-feature02-calibration-unknown`, `ds4-l0-consumer-kernel-calibration-fallback`, `ds4-l0-consumer-sdl-calibration-fallback` | Exact per-revision retail calibration bytes; physical sensor ground truth |
| Pairing / MAC | Current Linux USB uses `0x12`/16; earlier hid-sony USB/dongle used `0x81`/7 and MAC from offset 1, BT uniq from HIDP | `ds4-l0-device-feature12-pairing-unknown`, `ds4-l0-device-feature81-mac-unknown`, `ds4-l0-consumer-kernel-pairing12`, `ds4-l0-consumer-hidsony-feature81` | Which actual devices/firmwares implement each feature and privacy-safe identity fixtures |
| Firmware | Feature `0xA3`/49, HW version LE16 at bytes 35–36, FW LE16 at bytes 41–42 expected in Linux drivers | `ds4-l0-device-featurea3-firmware-unknown`, `ds4-l0-consumer-kernel-a3-optional`, `ds4-l0-consumer-hidsony-a3-probe-gate` | Authenticated retail firmware payload; SDL does not read it |
| Touch history | Kernel's USB packet reserves **three 9-byte touch reports**, BT **four**; each report has timestamp plus **two 4-byte contacts**. Secondary summary calls them “3/4 touch points,” which conflates *report history count* with *simultaneous fingers* | `ds4-l0-device-touch-count-conflict`, `ds4-l0-consumer-kernel-touch-report-buffer-count` | Actual active history count per firmware and frame; reconcile primary wiki wording |
| IMU and touch units | Signed gyro/accel LE16, motion timestamps, calibration per-axis from feature, 1920×942 touch coordinate convention | `ds4-l0-device-imu-and-touch-units` | Physical scale, orientation and timestamp rate across revisions |
| Variants | Sony `054c:05c4`, `054c:09cc`, `054c:0ba0` adapter are separate product/receiver concerns; kernel dongle has disconnect/hotplug/calibration state | `ds4-l0-device-revision-identity-unknown`, `ds4-l0-device-wireless-adapter-unknown`, `ds4-l0-consumer-revision-and-dongle-routing` | Exact descriptor and firmware/revision difference matrix |

## What this settles for virtualgamepad / part 2 decision table I

| Question | Finding at pinned source revision | Claim ID / evidence state |
| --- | --- | --- |
| Does a fabricated/stub feature `0xA3` determine DS4 acceptance? | **Yes for historical hid-sony v6.1**: required version request failure aborts its DS4 probe (hid-sony.c 1893–1915, 2850–2863). **No for modern hid-playstation as a fatal gate**: it warns and proceeds on missing `0xA3` (hid-playstation.c 2121–2145, 2791–2795). **No evidence SDL HIDAPI PS4 requests `0xA3`** (SDL_hidapi_ps4.c 76–80, 207–351, 462–647). A synthetic report can support older consumers, not certify physical firmware | `ds4-l0-consumer-hidsony-a3-probe-gate`, `ds4-l0-consumer-kernel-a3-optional`, `ds4-l0-consumer-sdl-a3-no-evidence` |
| Which calibration report starts enhanced motion and what if it fails? | SDL PS4 probes `0x02` then `0x05` on BT and defaults identity bias/scale on failure; old hid-sony treated failure as fatal, modern hid-playstation warns and allows less accurate IMU (SDL 462–647; Linux 1938–2116, 2801–2805) | `ds4-l0-consumer-sdl-calibration-fallback`, `ds4-l0-consumer-hidsony-calibration-gate`, `ds4-l0-consumer-kernel-calibration-fallback` |
| Which USB MAC feature is mandatory? | **Version-dependent consumer policy**: old hid-sony `0x81`/7 (2615–2638), newer hid-playstation `0x12`/16 (2148–2175). No independent retail feature matrix; don't hardcode a universal requirement from either kernel alone | `ds4-l0-consumer-hidsony-feature81`, `ds4-l0-consumer-kernel-pairing12`, device gaps for both |
| Is Bluetooth `0x11` the same as USB `0x01`? | **No**. BT enhanced path uses shifted prefix and CRC and a different output; initial BT minimal path can lack motion/touch | `ds4-l0-consumer-kernel-transport-parsers`, `ds4-l0-device-bt01-11-input-modes` |
| Does `0ba0` wireless adapter equal native DS4 USB? | **No evidence**. Kernel uses a dedicated dongle hotplug state and delayed calibration | `ds4-l0-consumer-revision-and-dongle-routing`, `ds4-l0-device-wireless-adapter-unknown` |
| How many touch points does the report contain? | **Conflicted terminology** in community secondary summary versus kernel's report history arrays: three USB/four BT *samples* holding two contact slots each. No primary retail packet comparison | `ds4-l0-device-touch-count-conflict` ↔ `ds4-l0-consumer-kernel-touch-report-buffer-count` |

Historical B evidence remains valid and limited: `ds4-vg-exp0009-sdl-standard-touch`, `ds4-vg-exp0011-combined-node-discovery`, `ds4-vg-exp0012-interrupted-split` etc. Historical DS4 combined node failed; interrupted split trial was **blocked**, not failed; source research here does not imply a present production regression or physical parity.

## Future lab gates (proposed only; no reference controller in this agent session)

| Gate | Test | Evidence to record |
| --- | --- | --- |
| E-P1 | Authorized genuine DS4 USB `05c4` and `09cc` read-only descriptor/feature inventory | Differentiate revision endpoints and report IDs, redacted hashes, firmware version |
| E-P2 | `0x02`, `0x12`, `0xA3`, `0x81` guarded GET_REPORT, including error paths | Identify actual feature population across revisions; never publish MAC/serial or pairing material |
| E-P3 | Fixed Linux 6.1 hid-sony vs modern hid-playstation start/stop comparison | Confirm probe gates for 0x81, 0x12, 0xA3 and calibration, without confusing host policy with device shape |
| E-P4 | USB vs BT separate input capture | Validate 0x01/0x11 report sizes, CRC and native button/IMU/touch layout with repeated reference sessions |
| E-P5 | DS4 touch packet differential | Count nine-byte touch samples and two contacts; test timestamp, no-contact and controller revision |
| E-P6 | SDL 3.2.0 PS4 HIDAPI and consumer app mapping | Enhanced mode/hint, motion, touch, range, power and failure handling; same-host physical vs virtual |
| E-P7 | Sony 0ba0 receiver dongle dedicated session | Reconnection, calibration worker, identity/ownership and safe teardown without assuming USB parity |
| E-P8 | Output LED/FF plus long-run reproducibility | Bound physical rumble/lightbar actuation and 3+ runs/host restart, no damage or invented fidelity |

**Cloud agent (realized-controller research parity)**

## Cloud controller gaps 2 — feature report 0x12 v2 USB source advance (2026-11-11)

**New scoped claim:** `ds4-cgap-feature12-v2-usb-read` (`source_supported`, `device`, `source_only`; supersedes `ds4-l0-device-feature12-pairing-unknown` only for the reported v2 USB read). Pinned, SHA-256-hashed [ControlDeck research note](https://github.com/ViniZap4/ControlDeck/blob/46151468605ba4d9e5c6378079bb56cd3c934333/DS4_PAIRING_SCOPE.md#L92-L107) reports success reading feature 0x12 on a physical DS4 v2, product 0x09CC, through macOS. It reports 16 bytes with controller identity positions 1–6 and previously paired host identity positions 10–15, interpreted little-endian. The same-lineage [probe implementation](https://github.com/ViniZap4/ControlDeck/blob/46151468605ba4d9e5c6378079bb56cd3c934333/spikes/DS4PairSpike/Sources/DS4PairSpike/DS4PairSpike.swift#L55-L105) documents the read-only call path. This is an **external self-reported hardware observation**, not a corpus experiment or independent replication; it does not establish pairing writes, v1, receiver, other firmware, or 0x81 coexistence. No identity values or payload bytes were imported.

**Still unchanged:** `ds4-l0-device-feature81-mac-unknown` (only old consumer expectations, no new pinned real-device feature 0x81 test); `ds4-l0-device-touch-count-conflict` (USB three / BT four *history samples*, each with two contact slots, not simultaneous finger counts); `ds4-l0-consumer-sdl-a3-no-evidence` (no new SDL PS4 request evidence). Physical #283–#286 remain not run; lightbar blink #287 excluded. Brief and decision boundaries: `docs/dualshock4-gaps-2.md`. No virtualgamepad implementation or acceptance cell was changed.
## Receiver lifecycle survey follow-up: DS4 USB adapter (source-only)

The Sony `054c:0ba0` USB wireless adapter is a **single-slot contrasting case** for virtualgamepad #165. Unlike Puck and xpad's wireless receiver listener, pinned `hid-playstation` creates the DS4 gamepad, motion input, touchpad, battery and lightbar objects during receiver probe, before an attached controller is reported. Its dedicated dongle input handler interprets report 0x01 status bit 2 as presence, schedules calibration on connect, and suppresses input parsing while disconnected or uncalibrated; it does **not** unregister those input objects on ordinary wireless loss. Thus a reconnect does not itself create a fresh evdev input object. This claim is limited to the reviewed Linux source, not observed event-node paths or hardware results. See `rcv-pattern-ds4-dongle-presence`, `rcv-pattern-ds4-node-persistence` and [pinned source, lines 2599–2651](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2599-L2651), [2723–2857](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2723-L2857), [2938–2948](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2938-L2948).

The adapter uses one DS4 HID output path for lightbar and rumble; the reviewed worker does not test dongle presence before issuing output, so absent-pad delivery and reconnect replay are **unverified** (`rcv-pattern-ds4-output-boundary`; [source, lines 2320–2386](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2320-L2386)). Do not equate the adapter's retained input objects with an always-connected controller, or treat an ordinary loss as a new presentation epoch. The original `ds4-l0-consumer-revision-and-dongle-routing` remains unchanged; physical adapter enumeration, output actuation and detach tests remain owner-only.

## P9b: Bluetooth-bus UHID consumer evidence — 2026-11-20

Source-only supplement: `ds4-bt-consumer-input-envelope`, `ds4-bt-consumer-output-effects`, `ds4-bt-consumer-calibration-open` and `ds4-bt-consumer-identity-uniq`. All four have `evidence_role: consumer`, `transport: source_only`, `experiments: []`. Ranked gaps and limitations: [p9b brief](../p9b-ds4-bt-uhid.md). Linux [input report/CRC](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2389-L2454), [output report/CRC](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2277-L2386), [calibration](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L1938-L2033), SDL [feature requests](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L462-L647) and [effects/CRC](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L924-L973) are the only primary consumer sources. No experiment, host run or physical device capture was performed. Exact retail BT descriptor, pairing, feature payload data and actual output response remain unknown. This does not promote any acceptance cell.

## Lightbar and blink (vg #287)

| Question | Finding at pinned source revision | Claim IDs |
| --- | --- | --- |
| How many LEDs does the DS4 have? | One RGB lightbar with hardware blink. Linux registers red, green, blue and global LED class devices, and only global implements blink. No player or mute LEDs are represented in these consumers. | `ds4-l0-led-inventory` |
| Where is blink in USB 0x05? | Flag 0x04 in valid_flag0 (byte 1). On duration at byte 9 and off duration at byte 10, in centiseconds, capped at 255 by Linux. | `ds4-l0-led-usb05-blink` |
| Where is blink in Bluetooth 0x11? | The same common block, shifted by two bytes: flag at byte 3, RGB at 8-10, on/off at 11 and 12, with a trailing CRC32. SDL never sets the blink flag over Bluetooth. | `ds4-l0-led-bt11-leds` |
| What colour does a host set by default? | Linux uses four player colours, and SDL uses seven player-index colours unless the application sets one. Neither blinks by default. | `ds4-l0-led-consumer-defaults` |

All four claims are consumer evidence, transport `source_only`, with no physical run. The brief is [`docs/ds4-led-blink.md`](../ds4-led-blink.md).
