# FM-1 Live: firmware compatibility and guide

[FM-1 Live](https://apps.apple.com/app/fm-1-live/id6836087409) (iPhone, iPad, Mac) and
[FM-1 Live for Android](https://play.google.com/store/apps/details?id=no.polarpatch.polarsignal) show what an M-VAVE
FM-1 is doing, big enough to read from across the room. It is free, with no ads, and made for people who find the
FM-1's small screen hard to read.

How much the app can show depends on the firmware on the FM-1. This page tells players which firmwares work with what,
and tells firmware makers how to add the missing parts. Each part is an open protocol, written by a different person,
and a firmware can add any one of them on its own.

| What the app shows | What the firmware needs | Protocol | Licence of the firmware side |
| --- | --- | --- | --- |
| **Play**: the keys light up as you play | USB-MIDI notes (almost every firmware already) | standard MIDI | – |
| **Sound**: waveform, spectrum, oscilloscope, level | USB audio (almost every firmware already) | standard USB audio | – |
| **Play**: a turned knob's name and value, huge; the menus read out | the FM-1 Screen Reader | [fm1-reader](https://github.com/charlesvestal/fm1-reader), Charles Vestal | MPL-2.0 (`announce.c` in fm1-base) |
| **Screen**: the FM-1's own screen, pixel for pixel | Big Screen, or fm1-base's screen mirror | [bigscreen.h](https://github.com/konsumer/foma/tree/main/bigscreen) (recommended), David Konsumer; [BIG_SCREEN.md](https://github.com/pfkellogg/fm1_open/blob/screen-out/BIG_SCREEN.md), Patrick F. Kellogg; [fm1-base](https://github.com/charlesvestal/fm1-base) `mirror = true` | MIT (`bigscreen.h`, `screen_mirror.c`); MPL-2.0 |
| **Screen**: the panel's lights, and the panel played from the app | Big Screen's Key Lights and remote panel, or fm1-base's mirror remote | [BIG_SCREEN.md](https://github.com/pfkellogg/fm1_open/blob/screen-out/BIG_SCREEN.md#key-lights-and-the-remote-panel-mit); fm1-base | MIT; MPL-2.0 |
| **Play**: buttons held, octave, knobs turned | PANEL OUT | [PANEL_OUT.md](https://github.com/PolarPatch/Arctic-scream-FM-1/blob/main/docs/PANEL_OUT.md), PolarPatch | CC0 protocol, MIT reference code |

**Which firmware has what:** [COMPATIBILITY.md](COMPATIBILITY.md)

**Adding it to your firmware:** [ADD-TO-YOUR-FIRMWARE.md](ADD-TO-YOUR-FIRMWARE.md)

## Why bother

Every protocol here is silent until an app asks for it, so a firmware that has them behaves exactly the same for
everyone else. A DAW on the same USB port never sees a byte. For players who can't read a 1.3-inch screen, it is the
difference between using your firmware and not. The same messages work with other apps too, such as
[FM-1 Big Screen](https://github.com/pfkellogg/fm1-mirror) on a computer.

## Credits

The protocols belong to their authors, and the links above go to their own documents, which are the reference. This
page only gathers them. Screen reader: Charles Vestal. Big Screen, Key Lights and the remote panel: Patrick F. Kellogg
([aikellogg.com](https://aikellogg.com)). Big Screen version 2 and `bigscreen.h`: David Konsumer. fm1-base and its
screen mirror: Charles Vestal. PANEL OUT: PolarPatch.

FM-1 Live is an independent app, not made or endorsed by M-VAVE. Found a mistake? Open an issue.

This page is dedicated to the public domain ([CC0 1.0](LICENSE)): copy any of it into your own docs.
