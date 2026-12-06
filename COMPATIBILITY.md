# Which firmware has what

FM-1 Live works with any firmware that speaks the protocols below. Each protocol has its own tests at its author's
repository, so a firmware that passes them works in the app. Nobody has to try every firmware by hand.

To avoid a second copy that falls out of date, this page points to the lists the authors keep themselves.

## Screen reader (knob names and values, menus)

**The best list is at Charles Vestal's [fm1-reader](https://github.com/charlesvestal/fm1-reader#readme).** It names
over fifty firmwares that have the screen reader, and the version it came in. Charles checks it now and then, so a
firmware that added the reader recently may not be on it yet. Every firmware built on
[fm1-base](https://github.com/charlesvestal/fm1-base) has it from the start. If yours isn't on the list, look in its
release notes for "screen reader", or just try it with FM-1 Live.

## Screen mirror (the FM-1's own screen)

**Big Screen.** Patrick F. Kellogg's [BIG_SCREEN.md](https://github.com/pfkellogg/fm1_open/blob/screen-out/BIG_SCREEN.md)
and [aikellogg.com](https://aikellogg.com/#/make-big-screen) say which firmwares send their screen, and where to get
Big Screen builds of firmwares that don't. Some firmwares have it built into their regular release, for example
Arctic Scream and SHRUB (V1.39 and newer). For others it comes as a separate Big Screen build.

**Key Lights and the remote panel** come with the Big Screen builds made at
[aikellogg.com](https://aikellogg.com/#/make-big-screen). Not every Big Screen firmware has them, and FM-1 Live works
without them.

**fm1-base's screen mirror.** A firmware built on [fm1-base](https://github.com/charlesvestal/fm1-base) can turn it on
with `mirror = true`. Its documentation says how.

## PANEL OUT (buttons, octave, knobs)

First in Arctic Scream 1.5.2. See [PANEL_OUT.md](https://github.com/PolarPatch/Arctic-scream-FM-1/blob/main/docs/PANEL_OUT.md).

## Keys and sound

Any firmware that sends USB-MIDI notes and has USB audio, which is nearly all of them.

## Your firmware isn't there?

[ADD-TO-YOUR-FIRMWARE.md](ADD-TO-YOUR-FIRMWARE.md) shows how to add each part. When you have, tell the protocol's
author so their list includes you.
