# Logitech G935 on Linux: the G1 key (pause) vs. the boom-mic switch

> An investigation of the conflict between the **G1** key (pause/play) and the
> hardware **boom-mic** mute switch on Logitech G935 headsets, and a proven
> solution that keeps both functions alive at the same time.

---

## ⚡ Quick start (copy → paste into a terminal)

> Verified on Ubuntu GNOME (Wayland), Solaar 1.1.20, Python 3.12+.
> `YOUR_USER` only appears in the Solaar rule, where it is expanded
> automatically via `$HOME`.

```bash
# ── 0. Dependencies ──────────────────────────────────────────────
sudo apt install -y solaar alsa-utils python3-dbus python3-evdev

# ── 1. Enable G-key diversion on the headset ─────────────────────
solaar config G935 divert-gkeys true

# ── 2. Solaar rule: G1 → pause script ────────────────────────────
mkdir -p ~/.config/solaar
cat > ~/.config/solaar/rules.yaml <<EOF
- Key: [G1, pressed]
- Execute: [$HOME/.local/bin/g935-playpause]
EOF

# ── 3. Play/pause script (MPRIS) ─────────────────────────────────
mkdir -p ~/.local/bin
cat > ~/.local/bin/g935-playpause <<'EOF'
#!/usr/bin/env python3
"""g935-playpause: toggle play/pause in the active MPRIS player."""
import sys
import dbus

PREFIX = "org.mpris.MediaPlayer2."
PLAYER_IFACE = "org.mpris.MediaPlayer2.Player"
PROPS_IFACE = "org.freedesktop.DBus.Properties"


def main():
    bus = dbus.SessionBus()
    names = [n for n in bus.list_names() if n.startswith(PREFIX)]

    players = []
    for name in names:
        try:
            obj = bus.get_object(name, "/org/mpris/MediaPlayer2")
            props = dbus.Interface(obj, PROPS_IFACE)
            status = str(props.Get(PLAYER_IFACE, "PlaybackStatus"))
            players.append((name, status))
        except dbus.DBusException:
            continue

    if not players:
        sys.exit(0)

    target = None
    for name, status in players:
        if status == "Playing":
            target = name
            break
    if target is None:
        target = players[0][0]

    try:
        obj = bus.get_object(target, "/org/mpris/MediaPlayer2")
        dbus.Interface(obj, PLAYER_IFACE).PlayPause()
    except dbus.DBusException:
        pass


if __name__ == "__main__":
    main()
EOF
chmod +x ~/.local/bin/g935-playpause

# ── 4. Mic daemon: boom sensor → ALSA mute ───────────────────────
cat > ~/.local/bin/g935-micd <<'EOF'
#!/usr/bin/env python3
"""g935-micd: with divert-gkeys ON the G935 firmware delegates the mic switch
to the host (raw report 0x08 on hidraw). This daemon listens for it and toggles
the ALSA 'Mic Capture Switch' (numid=3): 0x20 -> enabled, 0x10 -> muted."""
import glob
import os
import select
import subprocess
import sys
import time

QUIET = 0.09            # seconds of silence after 0x08 = end of contact bounce
RECONNECT_DELAY = 2.0   # seconds between reconnect attempts
USB_ID = "0A87"         # G935 USB product id
VALUE_DOWN = 0x20       # working position -> mic enabled
VALUE_UP = 0x10         # muted position -> mic disabled
MUTE_NUMID = "3"
ERR_EVENTS = select.POLLHUP | select.POLLERR | select.POLLNVAL


def find_hidraw():
    for hd in sorted(glob.glob("/sys/class/hidraw/hidraw*")):
        try:
            dev = os.path.realpath(hd)
        except OSError:
            continue
        if USB_ID in dev.upper():
            return "/dev/" + os.path.basename(hd)
    return None


def g935_card():
    try:
        with open("/proc/asound/cards", "r", encoding="utf-8") as f:
            for line in f:
                if "G935" in line:
                    return line.split()[0]
    except OSError:
        pass
    return None


def alsa_set(card, on):
    subprocess.run(["amixer", "-c", str(card), "cset",
                    "numid=" + MUTE_NUMID, "1" if on else "0"],
                   capture_output=True)


def log(msg):
    sys.stderr.write(time.strftime("%H:%M:%S ") + msg + "\n")
    sys.stderr.flush()


def watch_device(card, fd):
    poller = select.poll()
    poller.register(fd, select.POLLIN)

    last_data = None
    last_seen = 0.0
    last_acted = None

    while True:
        if last_data is not None:
            remaining = QUIET - (time.monotonic() - last_seen)
            timeout_ms = max(0, int(remaining * 1000))
        else:
            timeout_ms = None

        try:
            events = poller.poll(timeout_ms)
        except OSError as exc:
            log("poll error: " + str(exc))
            return

        for _, event in events:
            if event & ERR_EVENTS:
                log("device disconnected (poll event=0x%x)" % event)
                return
            if event & select.POLLIN:
                try:
                    data = os.read(fd, 64)
                except BlockingIOError:
                    continue
                except OSError as exc:
                    log("device disconnected (read: %s)" % exc)
                    return
                if not data:
                    log("device disconnected (EOF)")
                    return
                if data[0] == 0x08 and len(data) >= 2:
                    last_data = data[1]
                    last_seen = time.monotonic()

        if last_data is not None and (time.monotonic() - last_seen) >= QUIET:
            if last_data != last_acted:
                last_acted = last_data
                if last_data == VALUE_DOWN:
                    alsa_set(card, True)
                    log("boom down -> UNMUTED")
                elif last_data == VALUE_UP:
                    alsa_set(card, False)
                    log("boom up -> MUTED")
                else:
                    log("unknown sensor value 0x%02x" % last_data)
            last_data = None


def main():
    waiting_logged = False
    while True:
        card = g935_card()
        hidraw = find_hidraw()
        if not card or not hidraw:
            if not waiting_logged:
                log("waiting for G935...")
                waiting_logged = True
            time.sleep(RECONNECT_DELAY)
            continue

        try:
            fd = os.open(hidraw, os.O_RDWR | os.O_NONBLOCK)
        except OSError as exc:
            if not waiting_logged:
                log("failed to open %s (%s), retrying..." % (hidraw, exc))
                waiting_logged = True
            time.sleep(RECONNECT_DELAY)
            continue

        waiting_logged = False
        log("start, ALSA card %s, hidraw: %s" % (card, hidraw))
        alsa_set(card, True)
        try:
            watch_device(card, fd)
        finally:
            try:
                os.close(fd)
            except OSError:
                pass
        time.sleep(RECONNECT_DELAY)


if __name__ == "__main__":
    try:
        main()
    except KeyboardInterrupt:
        pass
EOF
chmod +x ~/.local/bin/g935-micd

# ── 5. systemd service (autostart) ───────────────────────────────
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/g935-micd.service <<'EOF'
[Unit]
Description=G935 mic mute daemon (boom sensor -> ALSA capture switch)
After=solaar.service

[Service]
ExecStart=%h/.local/bin/g935-micd
Restart=on-failure
RestartSec=2

[Install]
WantedBy=default.target
EOF
systemctl --user daemon-reload
systemctl --user enable --now g935-micd.service

# ── 6. Restart Solaar so the rule is picked up ───────────────────
solaar --window=hide &
```

**Check:** play a video → press **G1** (pause). Raise/lower the mic → it mutes /
activates, and the LED reacts.

---

## 1. Problem

**Logitech G935** headsets (USB `046d:0a87`, Unifying receiver) on Linux.
Two independent things were needed:

1. The **G1** key on the right ear cup — pause/play the video playing on the PC.
2. The **boom-mic switch** — raise it = mic muted (red LED on), lower it to the
   working position = mic enabled.

G1 initially worked via a Solaar rule. But it turned out that **one and the same
setting, `divert-gkeys`, controls both functions at once**:

| `divert-gkeys` | G1 (pause) | Mic (boom) |
|---|---|---|
| `false` | ❌ dead key | ✅ works (LED + mute) |
| `true`  | ✅ works   | ❌ broken (LED stuck, mic never activates) |

A solution is needed that keeps **both** functions alive.

---

## 2. Tools involved

| Tool | Role |
|---|---|
| **Solaar** 1.1.20 | Logitech device manager; rule `Key: [G1]` → run script; `GKEY {8010}` feature (`divert-gkeys`). |
| **hidraw / hidapi** | Raw HID reports of the headset (`/dev/hidrawN`). |
| **ALSA (`amixer`)** | `Mic Capture Switch` (G935 card, `numid=3`) — software mic mute. |
| **PipeWire / WirePlumber** | Audio stack; source `G935 Gaming Headset Mono`. |
| **MPRIS (D-Bus)** | Playback control (Chromium etc.) — `PlayPause()`. |
| **systemd --user** | Persistent mic daemon with autostart. |
| **python3-evdev** | Diagnostics: listening on `/dev/input/eventN`. |
| **HeadsetControl** | (Project context.) Installed for G935 control — battery/sidetone/LED; not part of the G1+mic solution. |

---

## 3. Investigation

### 3.1 First symptom

G1 works only with `divert-gkeys=true`. At the same time the mic "breaks": the
red LED stays on constantly, and the mic never activates when the boom is lowered.

### 3.2 Capturing HID++ events

Read the raw reports from the G935's hidraw (interface `1.3`, `0003:046D:0A87`)
while the user moved the mic and pressed G1. Two packet types:

```
08 20 / 08 10                 <- report 0x08, in clusters when the mic moves
11 ff 05 00 01 00 ...         <- report 0x11, feature 0x05 (GKEY), on G1 press
11 ff 05 00 00 00 ...         <- GKEY, G1 release
```

- **`0x11`** = HID++ long message; byte `05` = **GKEY** feature; data = bitmask
  of pressed G-keys (`01` = G1).
- **`0x08`** = a separate report that appears **only** when the mic moves.

### 3.3 Report descriptor

From `sysfs` (`.../0003:046D:0A87.0008/report_descriptor`):

- **Report `0x08`** — Usage Page `0x000b` (**Sensor**), two 1-bit Usages
  (`0x2f`, `0x20`). This is the **boom position sensor** (boom switch).
- **Report `0x11`** — Usage Page `0xff43`, Usage `0x0202` — the **HID++**
  channel (the same one HeadsetControl uses for the G633 family).

### 3.4 Isolating the conflict

| Test | `divert` | hidraw4 | `event5` (evdev) |
|---|---|---|---|
| Move mic | ON | `0x08` clusters ✅ | silence |
| G1 | ON | GKEY notifications ✅ | — |
| G1 | OFF | **silence** | **silence** ❌ |
| Move mic | OFF | (silence) | mic + LED ✅ |

Conclusion: with `divert OFF`, G1 is **completely silent** (neither hidraw nor
evdev) — the firmware ignores it. With `divert ON`, the mic sends `0x08`, but
nothing on the host handles it.

---

## 4. Root cause

The `divert-gkeys` option (GKEY feature `{8010}`) switches the **whole
key/switch subsystem** of the G935 between two firmware modes:

- **Standalone mode (`divert OFF`):** the firmware reads the mic switch itself,
  mutes by itself and drives the LED. G-keys are ignored.
- **Delegated mode (`divert ON`):** the firmware delegates handling to the host.
  G1 now sends HID++ notifications (caught by Solaar). **But** the mic switch
  also moves to "raw sensor" mode — the firmware sends `0x08` and **no longer
  mutes by itself**, expecting the host to mute.

On Windows this role is played by **G HUB** — it hears the sensor and mutes.
On Linux there is no G HUB, and **nothing listens for `0x08`**. The firmware
waits for the host, the host waits for the firmware. Both stay silent → the mic
is stuck, the LED stays on.

One switch controls both the G-keys and the mic switch; a host handler exists
only for G1 (the Solaar rule), and none for the mic sensor. Hence the conflict.

---

## 5. Resolution paths

### Path 1 — `divert ON` + mic sensor daemon ✅ (chosen)

- `divert-gkeys=true` → G1 works via the Solaar rule.
- A daemon listens for `0x08` on hidraw and toggles the ALSA `Mic Capture
  Switch`: `0x20` (working position) → enabled, `0x10` (muted) → disabled.
- **Pros:** both functions alive; simple daemon; does not touch evdev.
- **Cons:** the mic is muted in software (ALSA), not by the firmware hardware.

### Path 2 — `divert OFF` + G1 via evdev ❌ (rejected)

- Idea: keep the mic in its native mode and catch G1 on `/dev/input/event5`.
- **Why it fails:** with `divert OFF`, G1 produces no EV_KEY event on event5
  (verified by capture — silence). The firmware ignores the key. No event —
  nothing to intercept.

**Conclusion:** Path 2 was the canonical one, but it is impossible due to a
firmware quirk. Path 1 was chosen.

---

## 6. Solution

### 6.1 Files

| File | Purpose |
|---|---|
| `~/.config/solaar/rules.yaml` | Rule: `Key: [G1, pressed]` → `Execute: g935-playpause`. |
| `~/.local/bin/g935-playpause` | MPRIS `PlayPause()` on the active player (the one playing, or the first available). |
| `~/.local/bin/g935-micd` | Daemon: `0x08` → ALSA `Mic Capture Switch`. |
| `~/.config/systemd/user/g935-micd.service` | Autostart the daemon at login. |

### 6.2 How it works

1. `divert-gkeys=true` → the firmware sends both G1 (HID++) and the mic state (`0x08`).
2. **G1:** Solaar catches the GKEY notification → rule → `g935-playpause` → MPRIS pause.
3. **Mic:** `g935-micd` reads `0x08`, and after a `QUIET=0.09 s` silence (debounce
   of contact bounce) sets the ALSA mute according to the boom position.
4. The daemon finds hidraw by USB ID `0A87` (does not hardcode the number) and
   the ALSA card by the name `G935` — robust across reconnects.

---

## 7. Verification

```bash
# daemon alive and catching events
journalctl --user -u g935-micd -f
# expected when moving the mic:
#   boom down -> UNMUTED
#   boom up   -> MUTED

# mic state
amixer -c "$(grep -i g935 /proc/asound/cards | head -1 | awk '{print $1}')" cget numid=3

# divert enabled (in config.yaml; the firmware read always reports false)
grep '^  divert-gkeys' ~/.config/solaar/config.yaml
```

Manual test: play a video → **G1** = pause; lower/raise the mic =
mute/activate + LED.

---

## 8. Limitations / notes

- **~90 ms delay** between the boom move and the mute — this is the `QUIET`
  debounce (filtering sensor contact bounce). A lower value = faster, but risks
  missing bounce.
- **LED** is driven by the firmware; with `divert ON` it reacts to the boom
  position, but the software ALSA mute and the hardware LED are different
  mechanisms.
- **`divert-gkeys` is not readable from the firmware** (always returns `false`);
  the state is stored only in `~/.config/solaar/config.yaml`. Solaar applies it
  on connect.
- Requires a **running Solaar** (the G1 rule) and **hidraw permissions** (the
  ACL is present by default for this user).