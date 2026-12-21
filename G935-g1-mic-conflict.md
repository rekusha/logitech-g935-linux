# Logitech G935 на Linux: клавіша G1 (пауза) проти вимикача мікрофона

> Розслідування конфлікту між клавішею **G1** (пауза/відтворення) і апаратним
> вимикачем-важелем **мікрофона** (boom mute) у навушниках Logitech G935,
> та перевірене рішення, що працює обох функцій одночасно.

---

## ⚡ Швидкий старт (скопіюй → встав у термінал)

> Перевірено на Ubuntu GNOME (Wayland), Solaar 1.1.20, Python 3.12+.
> Заміни `YOUR_USER` лише там, де він зустрічається (у правилі Solaar він
> розгортається автоматично через `$HOME`).

```bash
# ── 0. Залежності ────────────────────────────────────────────────
sudo apt install -y solaar alsa-utils python3-dbus python3-evdev

# ── 1. Увімкнути перенаправлення G-клавіш навушника ──────────────
solaar config G935 divert-gkeys true

# ── 2. Правило Solaar: G1 → скрипт паузи ─────────────────────────
mkdir -p ~/.config/solaar
cat > ~/.config/solaar/rules.yaml <<EOF
- Key: [G1, pressed]
- Execute: [$HOME/.local/bin/g935-playpause]
EOF

# ── 3. Скрипт паузи/відтворення (MPRIS) ──────────────────────────
mkdir -p ~/.local/bin
cat > ~/.local/bin/g935-playpause <<'EOF'
#!/usr/bin/env python3
"""g935-playpause: перемикає паузу/відтворення в активному MPRIS-плеєрі."""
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

# ── 4. Демон мікрофона: датчик boom → ALSA-мьют ──────────────────
cat > ~/.local/bin/g935-micd <<'EOF'
#!/usr/bin/env python3
"""g935-micd: при divert-gkeys ON прошивка G935 делегує вимикач мікрофона
хосту (сирий репорт 0x08 на hidraw). Демон слухає його і перемикає ALSA
'Mic Capture Switch' (numid=3): 0x20 -> увімкнено, 0x10 -> вимкнено."""
import glob
import os
import select
import subprocess
import sys
import time

QUIET = 0.09            # с тиші без 0x08 = кінець трепетіння контакту
RECONNECT_DELAY = 2.0   # с між спробами перепідключення
USB_ID = "0A87"         # G935 USB product id
VALUE_DOWN = 0x20       # робоче положення -> мікрофон увімкнено
VALUE_UP = 0x10         # замьютоване положення -> мікрофон вимкнено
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
            log("помилка poll: " + str(exc))
            return

        for _, event in events:
            if event & ERR_EVENTS:
                log("пристрій відключено (poll event=0x%x)" % event)
                return
            if event & select.POLLIN:
                try:
                    data = os.read(fd, 64)
                except BlockingIOError:
                    continue
                except OSError as exc:
                    log("пристрій відключено (read: %s)" % exc)
                    return
                if not data:
                    log("пристрій відключено (EOF)")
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
                    log("невідоме значення датчика 0x%02x" % last_data)
            last_data = None


def main():
    waiting_logged = False
    while True:
        card = g935_card()
        hidraw = find_hidraw()
        if not card or not hidraw:
            if not waiting_logged:
                log("очікую G935...")
                waiting_logged = True
            time.sleep(RECONNECT_DELAY)
            continue

        try:
            fd = os.open(hidraw, os.O_RDWR | os.O_NONBLOCK)
        except OSError as exc:
            if not waiting_logged:
                log("не вдалося відкрити %s (%s), чекаю..." % (hidraw, exc))
                waiting_logged = True
            time.sleep(RECONNECT_DELAY)
            continue

        waiting_logged = False
        log("старт, ALSA карта %s, hidraw: %s" % (card, hidraw))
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

# ── 5. systemd-сервіс (автозапуск) ───────────────────────────────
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

# ── 6. Перезапустити Solaar, щоб правило підхопилось ─────────────
solaar --window=hide &
```

**Перевірка:** відтвори відео → натисни **G1** (пауза). Опусти/підніми мікрофон
→ він мьютиться/активується, LED реагує.

---

## 1. Problem

Навушники **Logitech G935** (USB `046d:0a87`, Unifying-приймач) на Linux.
Потрібно було дві незалежні речі:

1. **Клавіша G1** на правому чашці — ставити паузу/відтворення відео, що грає
   на ПК.
2. **Вимикач-важіль мікрофона** (boom) — піднімаєш вгору = мікрофон замьютований
   (горить червоний LED), опускаєш у робоче положення = мікрофон увімкнено.

Спочатку G1 запрацював через правило Solaar. Але з'ясувалось, що **одна й та сама
налаштована опція `divert-gkeys` керує обома функціями одночасно**:

| `divert-gkeys` | G1 (пауза) | Мікрофон (boom) |
|---|---|---|
| `false` | ❌ мертва клавіша | ✅ працює (LED + мьют) |
| `true`  | ✅ працює  | ❌ заламаний (LED завис, мікрофон не активується) |

Потрібне рішення, що робить **обидві** функції живими.

---

## 2. Задіяні інструменти

| Інструмент | Роль |
|---|---|
| **Solaar** 1.1.20 | Менеджер Logitech-пристроїв; правило `Key: [G1]` → виконати скрипт; фіча `GKEY {8010}` (`divert-gkeys`). |
| **hidraw / hidapi** | Сирі HID-репорти навушника (`/dev/hidrawN`). |
| **ALSA (`amixer`)** | `Mic Capture Switch` (карта G935, `numid=3`) — софтверний мьют мікрофона. |
| **PipeWire / WirePlumber** | Аудіо-стек; джерело `G935 Gaming Headset Моно`. |
| **MPRIS (D-Bus)** | Керування відтворенням (Chromium та ін.) — `PlayPause()`. |
| **systemd --user** | Постійний демон мікрофона з автозапуском. |
| **python3-evdev** | Діагностика: слухання `/dev/input/eventN`. |
| **HeadsetControl** | (Контекст проєкту.) Встановлено для керування G935 — батарея/sidetone/LED; до рішення G1+мікрофон не входив. |

---

## 3. Розслідування

### 3.1 Перший симптом

G1 працює лише при `divert-gkeys=true`. При цьому мікрофон «ламається»:
червоний LED горить постійно, мікрофон не активується при опусканні важеля.

### 3.2 Захоплення HID++-подій

Читав сирові репорти з hidraw G935 (інтерфейс `1.3`, `0003:046D:0A87`), поки
користувач рухав мікрофоном і тиснув G1. Два типи пакетів:

```
08 20 / 08 10                 <- репорт 0x08, кластерами при русі мікрофона
11 ff 05 00 01 00 ...         <- репорт 0x11, фіча 0x05 (GKEY), при натисканні G1
11 ff 05 00 00 00 ...         <- GKEY, відпускання G1
```

- **`0x11`** = HID++ long message; байт `05` = фіча **GKEY**; дані = біт-маска
  натиснутих G-клавіш (`01` = G1).
- **`0x08`** = окремий репорт, що з'являється **тільки** при русі мікрофона.

### 3.3 Опис репортів (report descriptor)

З `sysfs` (`.../0003:046D:0A87.0008/report_descriptor`):

- **Репорт `0x08`** — Usage Page `0x000b` (**Sensor**), два 1-бітні Usage
  (`0x2f`, `0x20`). Це **датчик положення мікрофона** (boom switch).
- **Репорт `0x11`** — Usage Page `0xff43`, Usage `0x0202` — канал **HID++**
  (те саме, що HeadsetControl використовує для G633-сімейства).

### 3.4 Ізоляція конфлікту

| Тест | `divert` | hidraw4 | `event5` (evdev) |
|---|---|---|---|
| Рух мікрофона | ON | `0x08`-кластера ✅ | тиша |
| G1 | ON | GKEY-сповіщення ✅ | — |
| G1 | OFF | **тиша** | **тиша** ❌ |
| Рух мікрофона | OFF | (тиша) | мікрофон + LED ✅ |

Висновок: при `divert OFF` G1 **мовчить повністю** (ні hidraw, ні evdev) —
прошивка його «ігнорує». При `divert ON` мікрофон надсилає `0x08`, але хост
його ніхто не обробляє.

---

## 4. Root cause

Опція `divert-gkeys` (фіча GKEY `{8010}`) перемикає **цілу підсистему клавіш/
вимикачів** G935 між двома режимами прошивки:

- **Самостійний режим (`divert OFF`):** прошивка сама читає вимикач мікрофона,
  сама мьютить і світить LED. G-клавіші ігноруються.
- **Дегогований режим (`divert ON`):** прошивка делегує обробку хосту. G1
  тепер надсилає HID++-сповіщення (ловить Solaar). **Але** вимикач мікрофона
  теж переходить у режим «сирий датчик» — прошивка надсилає `0x08` і **більше
  сама не мьютить**, очікуючи, що мікрофоном смьютить хост.

На Windows цю роль виконує **G HUB** — він чує датчик і мьютує. На Linux G HUB
немає, і **ніщо не слухає `0x08`**. Прошивка чекає на хост, хост — на прошивку.
Обидва мовчать → мікрофон зависає, LED горить.

Один перемикач керує і G-клавішами, і вимикачем мікрофона; хост-обробник є
лише для G1 (правило Solaar), а для датчика мікрофона — ні. Звідси конфлікт.

---

## 5. Шляхи вирішення

### Шлях 1 — `divert ON` + демон датчика мікрофона ✅ (обрано)

- `divert-gkeys=true` → G1 працює через правило Solaar.
- Демон слухає `0x08` на hidraw і перемикає ALSA `Mic Capture Switch`:
  `0x20` (робоче положення) → увімкнено, `0x10` (замьютоване) → вимкнено.
- **Плюси:** обидві функції живі; демон простий; не чіпає evdev.
- **Мінус:** мікрофон мьютиться софтверно (ALSA), а не апаратно прошивкою.

### Шлях 2 — `divert OFF` + G1 через evdev ❌ (відкинуто)

- Ідея: лишить мікрофон у рідному режимі, а G1 ловити на `/dev/input/event5`.
- **Чому не працює:** при `divert OFF` G1 не дає жодної EV_KEY-події на event5
  (перевірено захопленням — тиша). Прошивка клавішу ігнорує. Немає події —
  нічого перехоплювати.

**Висновок:** канонічним був Шлях 2, але він неможливий через особливість
прошивки. Обрано Шлях 1.

---

## 6. Solution

### 6.1 Файли

| Файл | Призначення |
|---|---|
| `~/.config/solaar/rules.yaml` | Правило: `Key: [G1, pressed]` → `Execute: g935-playpause`. |
| `~/.local/bin/g935-playpause` | MPRIS `PlayPause()` активному плеєру (який грає, або перший доступний). |
| `~/.local/bin/g935-micd` | Демон: `0x08` → ALSA `Mic Capture Switch`. |
| `~/.config/systemd/user/g935-micd.service` | Автозапуск демона з логіном. |

### 6.2 Як це працює

1. `divert-gkeys=true` → прошивка надсилає і G1 (HID++), і стан мікрофона (`0x08`).
2. **G1:** Solaar ловить GKEY-сповіщення → правило → `g935-playpause` → MPRIS-пауза.
3. **Мікрофон:** `g935-micd` читає `0x08`, після затишшя `QUIET=0.09 с` (дебаунс
   трепетіння контакту) ставить ALSA-мьют відповідно до положення важеля.
4. Демон шукає hidraw за USB ID `0A87` (не хардкодить номер) і карту ALSA за
   іменем `G935` — стійкий до перепідключень.

---

## 7. Verification

```bash
# демон живий і ловить події
journalctl --user -u g935-micd -f
# очікувано при русі мікрофона:
#   boom down -> UNMUTED
#   boom up   -> MUTED

# стан мікрофона
amixer -c "$(grep -i g935 /proc/asound/cards | head -1 | awk '{print $1}')" cget numid=3

# divert увімкнений (у config.yaml; саме читання прошивка завжди показує false)
grep '^  divert-gkeys' ~/.config/solaar/config.yaml
```

Ручний тест: відтвори відео → **G1** = пауза; опуст/підніми мікрофон =
мьют/активація + LED.

---

## 8. Limitations / notes

- **Затримка ~90 мс** між рухом важеля і мьютом — це дебаунс `QUIET` (фільтрація
  трепетіння контакту датчика). Менше значення = швидше, але ризик пропустити
  трепетіння.
- **LED** керується прошивкою; при `divert ON` він реагує на положення важеля,
  але софтверний ALSA-мьют і апаратний LED — різні механізми.
- **`divert-gkeys` не читається з прошивки** (завжди повертає `false`); стан
  зберігається лише у `~/.config/solaar/config.yaml`. Solaar застосовує його
  при підключенні.
- Потрібен **запущений Solaar** (правило G1) і **права на hidraw** (ACL є за
  замовчуванням у цього юзера).