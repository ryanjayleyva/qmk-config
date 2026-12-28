# Fifi Chocofi QMK Config

## Hardware

Fifi Chocofi (wired) with Pro Micro RP2040.
No RGB LEDs. No rotary encoders.
Use only 34 of 36 switches. The outermost thumb slot on each half is unused.

Use `crkbd/rev1` with `converter: rp2040_ce`.

## Layers

<img src="keymap.svg" alt="Fifi Chocofi keymap. BASE is Colemak-DH with home-row mods. Hold the left inner thumb for SYM, the right inner thumb for NUM, or both for MED." width="100%">

Configure four layers with a 3x5_3 split layout. Map Colemak-DH on the base layer
with mirrored homerow mod taps.

## Tapping Configuration

| Setting         | Value | Purpose                                |
| --------------- | ----- | -------------------------------------- |
| TAPPING_TERM    | 250   | Mod tap recognition window             |
| FLOW_TAP_TERM   | 150   | QMK Flow tap recognition window        |
| PERMISSIVE_HOLD | on    | Tap a modtap key then hold to hold     |
| CHORDAL_HOLD    | on    | Hold a modtap key on the opposite hand |

## Split Configuration

| Setting               | Value | Purpose                                  |
| --------------------- | ----- | ---------------------------------------- |
| SPLIT_WATCHDOG_ENABLE | on    | Reset a half that stops communicating    |
| SPLIT_USB_DETECT      | on    | Autodetect which half is the host half   |
| SPLIT_USB_TIMEOUT     | 2500  | Delay in ms before USB detection timeout |

## Build and Flash

```bash
qmk flash -kb crkbd/rev1 -km leyvarj -e CONVERT_TO=rp2040_ce
```

Double-tap reset on each half. Copy the uf2 file to the
RPI RP2 volume. Repeat for the other side.

## Files

| File       | Contents                                                                                              |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| keymap.c   | Keymap with four layers                                                                               |
| config.h   | Configure tap hold, mod tap, and split settings. Retain commented-out defines as dead code reference. |
| rules.mk   | Feature flags for the build                                                                           |
| keymap.svg | Keymap diagram of all four layers                                                                     |

## Acknowledgments

- [QMK Firmware](https://qmk.fm/)
- [QMK CLI](https://github.com/qmk/qmk_cli)
- [Foostan](https://github.com/foostan/) - Corne designer
- [Pavel Glushkov](https://github.com/pashutk) - Chocofi designer
- [Ray Cheng](https://github.com/raychengy) - Fifi designer
