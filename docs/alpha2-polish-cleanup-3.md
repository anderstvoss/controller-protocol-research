# Alpha 2 controller polish cleanup 3

Virtualgamepad source revision `3a6169cbf4bbbfa47e32d9142425028f5bc7b19b`.
Host software was Linux 7.3.0-1-mainline, SDL 3.4.20, and Dolphin 2609.
The shell reported `NoNewPrivs=1` and could open both UHID and uinput.
The operator ran the privileged scripts in the desktop terminal.

## Wii Remote retail descriptor

The operator triggered memory compaction before creation. Both retail
descriptor sessions completed the `wiimote` probe. The HID parent's
`HID_UNIQ` matched the typed identity for each session. The evdev children
exposed empty `uniq` values on this host.

| Revision | Driver probe | Typed HID uniq | Synthetic EEPROM | SDL default owned evdev joysticks | SDL default owned HIDAPI claims | Dolphin real slot |
| --- | --- | --- | --- | --- | --- | --- |
| Original | Completed | Equal | 4/4 | 1 | 0 | Connected |
| Plus (TR) | Completed | Equal | 4/4 | 1 | 0 | Connected |

The run kept Dolphin closed during the EEPROM and SDL observations. A separate
Dolphin process used an isolated profile and matched its open hidraw descriptor
to the owned node before it logged a real-slot connection. The operator
restored both ACLs. Comparison against the saved originals and disappearance of
both HID parents verified cleanup.

The cleanup 1 synthetic-descriptor baseline also recorded a completed Wiimote
probe, typed HID uniq equality, four matching EEPROM chunks, one default SDL
evdev joystick, and zero default SDL HIDAPI claims. The retail-descriptor run
reproduced those observations for Original and Plus. Cleanup 1 did not report
a Dolphin result in the baseline host receipt.
[Cleanup 1 host evidence](alpha2-polish-host-evidence.md).

## USB generic binding

The operator recorded the original value of
`/sys/module/hid/parameters/ignore_special_drivers` as `0`. Linux declares the
parameter as an integer. The operator wrote `1` and confirmed the readback.
[Linux HID core](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-core.c).

| Family | Generic binds | Owned evdev opens | SDL evdev opens | SDL HIDAPI opens on owned hidraw | Owned HID parents removed |
| --- | --- | --- | --- | --- | --- |
| DualSense | 3/3 | 3/3 | 3/3 | 0/3 | 3/3 |
| DualShock 4 | 3/3 | 3/3 | 3/3 | 0/3 | 3/3 |
| Switch Pro | 3/3 | 3/3 | 3/3 | 0/3 | 3/3 |

All nine generic sessions exposed one accessible evdev node and one
read/write-accessible hidraw node. The SDL evdev probe disabled HIDAPI and
matched the exact owned evdev path. The SDL HIDAPI probe enabled HIDAPI and
targeted the exact owned hidraw path.

After the operator restored the original value, fresh sessions bound to
`playstation` for DualSense and DualShock 4 and `nintendo` for Switch Pro.
Each stock round opened the owned SDL evdev gamepad and removed its HID
parent. The same exact-path SDL HIDAPI probe recorded zero opens for all
three stock controls on this run while Steam was running. Cleanup 1
recorded successful stock HIDAPI opens. The cleanup 3 HIDAPI results
therefore establish what this run observed, with the cause of the stock
difference unresolved.

### Steam Switch Pro generic arm

After three failed preflights, including two desktop-session relaunches, the
next Steam launch passed with generic matching enabled. A fresh Bluetooth-bus DualSense
appeared at 3 seconds and 15 seconds with no new type `147` log line.
Steam then opened the exact generic USB Switch Pro hidraw node. The Controller
page showed no Switch Pro entry and the same launch logged two new type
`147` errors during the Switch Pro session. The owned node was removed. The listing and
neutral-state result is inconclusive because the controller list failed to
decode. [Steam controller-list investigation](https://github.com/anderstvoss/virtualgamepad/issues/511).

## Steam DualSense gyro

### Calibration and input layout

The default feature `0x05` encodes zero gyro biases, opposite references of
`±32000` counts, and positive and negative speed references of `2000` degrees
per second. The resulting synthetic scale is 16 raw counts per degree per
second. Linux and SDL read those fields at the same byte offsets. SDL's
published calibration logic accepts these biases and scale.
[Linux PlayStation driver calibration](https://linux.googlesource.com/linux/kernel/git/torvalds/linux/+/6c790212c588fddeb0d852f2790840753bb604b1/drivers/hid/hid-playstation.c#1016)
· [SDL 3.4.20 calibration](https://github.com/libsdl-org/SDL/blob/release-3.4.20/src/joystick/hidapi/SDL_hidapi_ps5.c#L551-L645).

The USB `0x01` and enhanced Bluetooth `0x31` reports use the same common
body. The one-byte counter is at common byte 6, gyro at byte 15,
accelerometer at byte 21, and the 32-bit sensor clock at byte 27. The UHID protocol uses the monotonic service time in microseconds multiplied
by three and increments the one-byte counter with each emitted report. The
protocol schedules the next frame after 4 ms on USB or 1 ms on Bluetooth. Common bytes 11 through 14 are
zero. SDL treats those four bytes as a separate packet sequence and checks
them for staleness in its dongle path. Steam's use of those bytes for these
UHID transports remains unknown.
[SDL report layouts](https://github.com/libsdl-org/SDL/blob/release-3.4.20/src/joystick/hidapi/SDL_hidapi_ps5.c#L76-L123)
· [SDL packet validation](https://github.com/libsdl-org/SDL/blob/release-3.4.20/src/joystick/hidapi/SDL_hidapi_ps5.c#L1428-L1456).

SDL's public sensor-enable path requests feature `0x05` and enables
application delivery in enhanced mode. This gives a public compatibility
reference. The Steam client's private parser and sensor-control policy remain
unknown.
[SDL sensor enable](https://github.com/libsdl-org/SDL/blob/release-3.4.20/src/joystick/hidapi/SDL_hidapi_ps5.c#L1067-L1082).

### Qualified Steam runs

A fresh Bluetooth DualSense passed the listing preflight at 3 and 15 seconds
after the final desktop-session relaunch, with zero new type `147` errors.
The stock drivers were restored for this launch. Each measured transport
reused its own caller-supplied synthetic identity after a five-second
connection. Steam held the exact owned hidraw node during priming and during
the neutral, sustained gyro, and return-to-neutral phases. Each measured
gyro stimulus ran for nine seconds.

| Transport | Successful feature GET replies (`0x05` / `0x09` / `0x20`) | Asynchronous outputs | Matching stimulated reports | Steam display, in panel order | Return to neutral |
| --- | --- | --- | --- | --- | --- |
| USB UHID | 3 / 2 / 2 | 13 × `0x02` | 1957/1957 | +200.0, −399.9, −299.9 °/s | 0.0 °/s on all axes |
| Bluetooth UHID | 2 / 2 / 2 | 7 × `0x31` | 7021/7021 | +200.0, −399.9, −299.9 °/s | 0.0 °/s on all axes |

Every adjacent pair of stimulated reports advanced the clock and the
one-byte counter. All enhanced Bluetooth
reports in the three measured phases passed CRC verification. There were
zero SET_REPORT requests, zero outstanding requests on close, and zero
type `147` errors during the screen captures. The trace combines kernel
and Steam traffic. None of the asynchronous outputs identified a dedicated
motion-enable or sensor-rate command. Asynchronous UHID outputs carry no
request ID or reply, and feature reads received success acknowledgements.

Both panels responded under the qualified conditions. The comparison
did not isolate Steam launch state, identity reuse, or report cadence as the
cause of the cleanup 2 neutral display. Both gyro investigation rows remain
inconclusive on cause. No provider bug was established. Both owned devices
were removed. [Cleanup 2 gyro observation](alpha2-polish-cleanup-2.md).

## First-generation DualShock 4

The physical first-generation DualShock 4 was unavailable. The USB and
Bluetooth comparisons are deferred until after Alpha 2.
