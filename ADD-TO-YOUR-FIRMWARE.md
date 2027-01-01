# Adding FM-1 Live support to your firmware

Each part below stands alone: add one, and that part of the app lights up. All of them stay silent until an app asks,
and none of them changes what your firmware does for anyone not using an app. The authors' own documents are the
reference; this page only says where to start and what to check.

## 0. The basics: USB-MIDI and USB audio

Most firmwares already have these. FM-1 Live finds the FM-1 by its USB-MIDI port name, so **put "FM-1", "FM1" or your
firmware's name in the port name** (the app also knows Felucca, Arctic, SLOOP, Dinghy, GR!MM, X0X, Optimist, Melodee and
LOOM-8). The keys light from note-on and note-off on the keys' channel. The Sound room listens to the FM-1's USB audio
input.

## 1. The screen reader (knob names and values, menus)

By Charles Vestal. Read [fm1-reader's "For firmware developers"](https://github.com/charlesvestal/fm1-reader#for-firmware-developers).

A firmware on [fm1-base](https://github.com/charlesvestal/fm1-base) already has it. Others copy fm1-base's
`device/announce.c` and the generated word list with `tools/sync_announce.sh` from fm1-reader, then tell it what is on
screen. The code is MPL-2.0, which GPL firmwares can carry. fm1-reader's README also has a section on adding it with a
coding agent.

Check: turn a knob with FM-1 Live open. Its name and value should fill the Play room.

## 2. The screen mirror (Big Screen)

By Patrick F. Kellogg (version 1) and David Konsumer (version 2). The recommended code is
[bigscreen.h](https://github.com/konsumer/foma/tree/main/bigscreen): one MIT-licensed C99 header that speaks both
versions. Its [README](https://github.com/konsumer/foma/tree/main/bigscreen#on-the-device) shows how to add it. It reads
the screen from an RGB565 framebuffer in RAM.

Version 2 sends only the parts of the screen that changed, in a more compact form, so it is faster and lighter on small
viewers. **FM-1 Live currently uses version 1**, and the header answers in the version the app asks for, so adding it
covers both (one at a time: while a version 2 app is connected, a version 1 app gets no picture).

The header only does the screen. Key Lights, the remote panel (section 3) and the sound's name are not in it: for those,
read Patrick's [BIG_SCREEN.md](https://github.com/pfkellogg/fm1_open/blob/screen-out/BIG_SCREEN.md).
His drop-in version 1 code is in [screen_mirror/](https://github.com/pfkellogg/fm1_open/tree/screen-out/screen_mirror)
(`screen_mirror.c`, `screen_mirror.h`, a test), also MIT.

In short, for version 1: the app sends `F0 7D 46 53 00 F7` about once a second, and the firmware sends each screen row it
paints, run-length coded, until 3 seconds after the last hello. Optionally it sends the sound's name too. Answer on the
port that asked (USB or Bluetooth), and check that your USB queue has room: BIG_SCREEN.md says how big a send ring needs
to be.

The alternative, if your firmware is built on fm1-base, is fm1-base's own screen mirror: set `mirror = true` in
`fm1.toml`. FM-1 Live reads both.

Check: open the Screen room. Your screen should appear within a second.

## 3. Key Lights and the remote panel

Also by Patrick, in BIG_SCREEN.md under
["Key Lights and the remote panel (MIT)"](https://github.com/pfkellogg/fm1_open/blob/screen-out/BIG_SCREEN.md#key-lights-and-the-remote-panel-mit).
While the app sends screen hellos, the firmware sends which keys and buttons are lit (`05`). The app can then turn
knobs (`04`) and press buttons and keys (`07`). FM-1 Live never sends `06` (MASTER): the volume stays with the hand on
the real knob.

Check: the keys and buttons in the Screen room light as they do on the FM-1, and "Play the panel" appears.

## 4. PANEL OUT (buttons, octave, knobs)

By PolarPatch. Read [PANEL_OUT.md](https://github.com/PolarPatch/Arctic-scream-FM-1/blob/main/docs/PANEL_OUT.md). The
protocol is CC0 and the reference code `panel_out.c` is MIT, so it can be copied as it is. It only reports: an app
can't change anything through it.

Check: hold a button on the FM-1. It should light on the FM-1 the app draws.

## Tell us

Added one of these? Tell the protocol's author, so their list includes your firmware: Charles Vestal for the screen
reader, Patrick F. Kellogg for Big Screen. Questions about this page, or something here that's wrong: open an issue.
