# DualShock 4 lightbar and blink

The DualShock 4 has one LED function: an RGB lightbar with hardware blink. It has no player-indicator or mute LEDs. Everything here comes from source evidence in the Linux and SDL consumer code. Nothing here is a physical observation, and no DS4 was on hand.

Pinned sources:
- Linux `hid-playstation.c` at 4056b3c (`audio-linux-hid-playstation`): [flags](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L390-L399), [layout](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L508-L539), [blink callbacks](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2209-L2266), [output](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2357-L2373), [defaults and inventory](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2699-L2747), [registration](https://github.com/torvalds/linux/blob/4056b3c9d3c92ea45955641dbafeb9b960e146ef/drivers/hid/hid-playstation.c#L2833-L2849).
- SDL `SDL_hidapi_ps4.c` at 535d80b (`audio-sdl-ps4`): [effects](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L109-L123), [player colours](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L234-L257), [default selection](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L667-L674), [transport flags](https://github.com/libsdl-org/SDL/blob/535d80badefc83c5c527ec5748f2a20d6a9310fe/src/joystick/hidapi/SDL_hidapi_ps4.c#L948-L956).

Consumer code is cited and restated, never excerpted.

## Wire layout

Byte numbers count the report ID as byte 0.

| Field | USB 0x05 byte | BT 0x11 byte | Valid bit | Values | Claims |
| --- | --- | --- | --- | --- | --- |
| valid_flag0 | 1 | 3 | — | 0x01 motor, 0x02 lightbar, 0x04 blink | `ds4-l0-led-usb05-blink`, `ds4-l0-led-bt11-leds` |
| Lightbar red, green, blue | 6-8 | 8-10 | valid_flag0 0x02 | 0-255 per channel | `ds4-l0-led-usb05-blink`, `ds4-l0-led-bt11-leds` |
| Blink on duration | 9 | 11 | valid_flag0 0x04 | centiseconds, 0-255 | `ds4-l0-led-usb05-blink`, `ds4-l0-led-bt11-leds` |
| Blink off duration | 10 | 12 | valid_flag0 0x04 | centiseconds, 0-255 | `ds4-l0-led-usb05-blink`, `ds4-l0-led-bt11-leds` |

## Consumer behaviour

**Linux** exposes the lightbar as four LED class devices: red, green, blue and global (`ds4-l0-led-inventory`). Only the global device implements blink.
- It converts LED-class milliseconds to centiseconds and caps the result at 255.
- A request with both durations zero becomes 50/50.
- Setting brightness to zero clears both durations.
- It writes the blink fields only when it sets flag 0x04, on either transport.

**SDL** has on and off delay fields in its effects state.
- On USB it sends flags 0x07, so the blink fields are always valid and normally zero.
- On Bluetooth it sends 0x03, so it never updates blink there.

**Default colours** (`ds4-l0-led-consumer-defaults`) are host policy, not device state:
- Linux picks one of four per-player colours at probe.
- SDL picks one of seven player-index colours unless the application sets one.
- Neither starts a blink by default.

## No evidence

The following are untested:
- retail blink timing accuracy,
- what the firmware does with values above its own limit,
- the interaction between blink and lightbar brightness on the device,
- the retail power-on colour.

These need a physical DS4 (ledger gate E-P8).
