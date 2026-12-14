# Logitech G935 on Linux — G1 key & boom-mic fix

Fix the conflict between the **G1** key (pause/play) and the **boom-mic** mute
switch on **Logitech G935** headsets running **Linux**.

A single Solaar setting — `divert-gkeys` — controls both functions at once, so
they cannot work together out of the box:

| `divert-gkeys` | G1 (pause) | Mic (boom) |
|---|---|---|
| `false` | ❌ dead key | ✅ works |
| `true`  | ✅ works   | ❌ broken (LED stuck, mic never activates) |

This repo documents the full investigation (HID++ captures, report descriptor,
root cause in the G935 firmware) and ships a working solution that keeps **both**
functions alive: `divert-gkeys=true` plus a small daemon that maps the boom
sensor (HID report `0x08`) to the ALSA mic capture switch.

## Documents

| Language | File |
|---|---|
| 🇬🇧 English | [G935-g1-mic-conflict.en.md](G935-g1-mic-conflict.en.md) |
| 🇺🇦 Українською | [G935-g1-mic-conflict.md](G935-g1-mic-conflict.md) |

## Quick start

Each document starts with a **⚡ Quick start** section — a single copy-paste
block that installs everything:

- Solaar rule: `G1` → pause/play script (MPRIS)
- `g935-playpause` — MPRIS play/pause toggle
- `g935-micd` — boom-sensor → ALSA mic-mute daemon
- `g935-micd.service` — systemd user service (autostart)

```bash
# the full setup is in the "Quick start" section of either document
```

## Tools involved

Solaar · hidraw/hidapi · ALSA (amixer) · PipeWire · MPRIS (D-Bus) ·
systemd --user · python3-evdev · (HeadsetControl for battery/sidetone/LED)

## Keywords

Logitech G935, Linux, Ubuntu, GNOME, Wayland, Solaar, G1 key, pause, boom mic,
microphone mute, headset, headphones, USB audio, ALSA, PipeWire, MPRIS,
divert-gkeys, HeadsetControl.