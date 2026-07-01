# K1C 2025 + Phaetus DXC Onboard Omron Filament Sensor — Diagnosis & Fix

Target machine: Creality **K1C 2025** (`K1C-2025_V1.0.0.x`). Toolhead board =
**NOZZLE-K1M_V11** (also referred to as the "2025"/"2026" toolhead board; "K1M" = the
K1 **Max** nozzle-board lineage), nozzle MCU = **CH32V203** (RISC-V). Phaetus DXC extruder
with the onboard Omron D2F microswitch plugged into the toolhead PCB's 3‑pin filament port.
Stock rear/enclosure filament sensor removed (lid‑riser mod).

Symptom being fixed: `filament_detected` stays stuck `true` during insert/remove, on
`switch_pin: !PD7`, `PD7`, and `^!PD7` alike.

---

## TL;DR — the root cause

The config is watching the **wrong MCU**.

```
[filament_switch_sensor filament_sensor]
switch_pin: !PD7          <-- PD7 has NO mcu prefix => it is a MAINBOARD pin
```

`PD7` (no prefix) is a pin on the **main control board** — it is where the *stock rear
enclosure sensor* was wired (that sensor is confirmed working on `!PD7`). You **removed**
that sensor, so `PD7` is now a disconnected/floating input that reads a constant level.
No amount of `!` / `^` polarity/pullup fiddling can make a disconnected pin toggle — which
is exactly the "stuck‑high `true`, no state change" behavior recorded in the notes.

The Omron sensor is physically on the **toolhead PCB**, so its signal arrives at the
**`nozzle_mcu` (CH32V203)**, not the mainboard. The pin reference must carry the
`nozzle_mcu:` prefix:

```
switch_pin: <pullup/invert>nozzle_mcu:P??
```

This matches how every stock K1/K1C already wires its *toolhead* runout sensor
(`[filament_switch_sensor filament_sensor_2] switch_pin: !nozzle_mcu:PA10` on the
pre‑2025 GD32 boards — see `config/K1C_CR4CU220812S12/printer.cfg` in this repo).

### Why the usual `nozzle_mcu:PA10` answer does NOT work on the 2025 board
On the pre‑2025 GD32 toolhead the sensor pin is `PA10`. On **your** 2025 CH32V203 toolhead
the identify string is:

```
MCU=ch32v203x8 CLOCK_FREQ=144000000 RESERVE_PINS_serial=PA10,PA9 SERIAL_BAUD=230400
```

`PA10` **and** `PA9` are reserved for the nozzle‑MCU UART. They are gone. So the old
copy‑paste pin is unavailable, which is why the pre‑2025 guides are a dead end here.

### Which physical connector — and why the pin is unknown (not just "PA8")
This board is the **NOZZLE-K1M** family — the *K1 Max* nozzle-board lineage (the "K1M"
silkscreen), respun for 2025/2026 with the CH32V203. On these boards there are two
separate places a sensor can live:

- **Creality's stock toolhead filament connector.** This is the accessible 3‑pin port the
  DXC is designed to mate with (that's what your "wire swap" was about — matching the
  DXC's wire order to Creality's port). On the GD32 boards this connector is
  `nozzle_mcu:PA10`. On your 2025 CH32V203, `PA10` is now the UART, so Creality **remapped
  this connector to a different GPIO and never published which.** *That remapped pin is the
  real target.*
- **The BLTouch pads `PA8`/`PA9`.** People repurpose these for aftermarket sensors, but
  they're tiny, on the back of the double‑PCB stack, and awkward to reach — the DXC does
  **not** use them. `PA8` is therefore only a *fallback guess*, not the likely answer.

Bottom line: the correct pin is whatever GPIO the 2025 board routes its filament connector
to, and it is undocumented. Don't guess — recover it with Step 1, or scan for it in Step 2.
Test order for candidates: any pin Step 1 reveals first, then `PA8`, then the remaining
free GPIOs. `PA9`/`PA10` are off‑limits (UART).

---

## Step 0 — Wiring sanity check (do this once, with a multimeter)

The DXC 3‑pin port is **5V / GND / SIG**. You already had to do a "wire swap," and the
2025 port order can differ from older boards, so verify before chasing software:

1. Power on. At the toolhead 3‑pin connector, confirm **~5V** between the 5V and GND pins.
2. Confirm the Omron's common/contact are wired so the switch makes/breaks the **SIG**
   line to GND (not to 5V). A bare D2F is COM + NO/NC; the DXC harness brings that out on
   SIG. If SIG is tied to 5V instead of the switch, it will read constant — fix the crimp.
3. Do **not** feed 5V logic into the MCU input. `nozzle_mcu` is 3.3V. The Creality port's
   SIG line is 3.3V‑logic‑safe (the stock toolhead sensor uses it); the 5V pin is only to
   power the sensor. If your DXC sensor actively drives SIG at 5V, add a level shim — but
   for a plain D2F switch to GND you just use Klipper's internal pull‑up (`^`).

If 5V/GND/SIG all check out, the remaining problem is 100% the Klipper pin — continue.

---

## Step 1 — Fastest path: read the pin straight from the factory config

The stock 2025 firmware knows the toolhead pin map. Two places to look, over SSH:

```bash
ssh -i ~/.ssh/k1c_2025_root root@192.168.1.152

# a) what the LIVE config already assigns on the nozzle_mcu (this tells you which
#    pins are TAKEN — the filament port is one of the remaining GPIOs):
grep -n "nozzle_mcu" /usr/data/printer_data/config/printer.cfg

# b) the pristine factory backup — if Creality defined a toolhead sensor at all,
#    its pin is named here:
mkdir -p /tmp/facts && tar -xf /usr/data/root-backup/printer_cfg.tar -C /tmp/facts 2>/dev/null
grep -rniE "filament|switch_pin|nozzle_mcu:PA8|runout" /tmp/facts
```

If you find a `filament_switch_sensor` / `filament_sensor_2` line with a `nozzle_mcu:P??`
pin, that is your answer — skip to Step 3 and use that exact pin. If nothing turns up
(2025 stock shipped only the mainboard `PD7` sensor), go to Step 2 to find it empirically.

---

## Step 2 — Empirically find the correct nozzle_mcu pin (guaranteed method)

First run Step‑1(a) and write down every `nozzle_mcu:P??` pin already in use (extruder
step/dir/enable/uart, heater, thermistor, fans, adxl). The filament connector is one of
the **remaining** GPIOs. Then define throwaway sensors on those free pins at once, restart
once, and watch which one flips as you flick the Omron lever.

Append a temporary scan block to `printer.cfg` (keep `pause_on_runout: false` so nothing
pauses during the test). Enable the candidates that are **not** in your used‑pin list —
prioritized shortlist first, but the winner is defined by the test, not the order:

```ini
# ---- TEMP FILAMENT-PIN SCAN (delete after you find the pin) ----
# Enable ONLY pins that Step-1(a) did NOT list as used. Never PA9/PA10 (UART).
[filament_switch_sensor scan_pa8]
switch_pin: ^nozzle_mcu:PA8
pause_on_runout: false

[filament_switch_sensor scan_pa15]
switch_pin: ^nozzle_mcu:PA15
pause_on_runout: false

#[filament_switch_sensor scan_pc13]
#switch_pin: ^nozzle_mcu:PC13
#pause_on_runout: false
#[filament_switch_sensor scan_pc14]
#switch_pin: ^nozzle_mcu:PC14
#pause_on_runout: false
#[filament_switch_sensor scan_pc15]
#switch_pin: ^nozzle_mcu:PC15
#pause_on_runout: false
#[filament_switch_sensor scan_pb0]
#switch_pin: ^nozzle_mcu:PB0
#pause_on_runout: false
# ...add any other free PA/PB/PC GPIO the same way until one toggles.
```

- If Klipper refuses to start with *"pin ... used multiple times"* or *"Unable to
  configure"* for a candidate, that pin is already taken — remove that one and restart.
  (This is itself useful: it eliminates a pin.)
- Never scan `PA9`/`PA10` — reserved for the UART.

Restart Klipper, then poll each scan sensor while inserting/removing filament (reuse the
Moonraker pattern already in your notes):

```bash
# query all scan sensors at once; run it with filament IN, then OUT and diff the output:
curl -s "http://192.168.1.152:7125/printer/objects/query?filament_switch_sensor%20scan_pa8&filament_switch_sensor%20scan_pa15"
# extend the query string with each scan_* you defined
```

The scan sensor whose `filament_detected` **changes** between loaded and unloaded is on the
correct pin. That is the pin the 3‑pin port is wired to.

> Faster interactive alternative in the Fluidd/Mainsail console:
> `QUERY_FILAMENT_SENSOR SENSOR=scan_pa8` before and after moving the lever.

---

## Step 3 — Apply the real filament sensor config

Delete the TEMP scan block. Replace the broken `filament_sensor` section with the correct
pin you just confirmed in Step 1 or 2 (the example uses `PA8` as a placeholder —
**substitute the pin that actually toggled**):

```ini
[filament_switch_sensor filament_sensor]
pause_on_runout: true
switch_pin: ^nozzle_mcu:PA8        # <-- your confirmed pin + polarity (see Step 4)
runout_gcode:
  {% if printer.extruder.can_extrude|lower == 'true' %}
    G91
    G0 E30 F600
    G90
  {% endif %}
```

Keeping the section name `filament_sensor` means your existing macros
(`SET_FILAMENT_SENSOR SENSOR=filament_sensor ...`) and the `pause_on_runout` behavior keep
working unchanged.

---

## Step 4 — Get the polarity/pull‑up right (loaded must read `True`)

The Omron is a mechanical switch, so the electrical convention depends on whether it wires
COM→GND (needs internal pull‑up `^`) and whether the lever is pressed by *present* or
*absent* filament. Don't guess — test the four combinations and keep the one that gives:

| Filament state | Desired `filament_detected` |
|----------------|------------------------------|
| Loaded         | `True`                       |
| Removed        | `False`                      |

Try in this order, restarting after each edit, until the table holds:

1. `switch_pin: ^nozzle_mcu:PA8`   (pull‑up, non‑inverted)
2. `switch_pin: ^!nozzle_mcu:PA8`  (pull‑up, inverted)
3. `switch_pin: nozzle_mcu:PA8`    (no pull‑up)  — only if the DXC board drives SIG itself
4. `switch_pin: !nozzle_mcu:PA8`   (no pull‑up, inverted)

`^` = enable MCU internal pull‑up. `!` = invert logic. For a plain D2F switch to GND,
option 1 or 2 is almost always correct.

### Verify

```bash
# console:
QUERY_FILAMENT_SENSOR SENSOR=filament_sensor       # flick lever, run again

# or Moonraker, loaded vs unloaded:
curl -s "http://192.168.1.152:7125/printer/objects/query?filament_switch_sensor%20filament_sensor"
```

When `filament_detected` tracks the lever, run `SAVE_CONFIG` (or just keep the edited
`printer.cfg`) and you're done. Do a real runout test mid‑print to confirm the pause fires.

---

## Safety / rollback

```bash
# back up before editing (matches your existing backup convention):
cp /usr/data/printer_data/config/printer.cfg \
   /usr/data/printer_data/config/printer.cfg.pre-omron-$(date +%Y%m%d-%H%M%S)
```

Interim runout protection: if you need to print before this is solved, the stock rear
sensor path on `!PD7` still works — but you removed that sensor for the lid riser, so
until the Omron is mapped you effectively have **no** runout detection. Don't run long
unattended prints in that window.

---

## Quick reference

| Board | Toolhead filament pin | Notes |
|-------|----------------------|-------|
| Pre‑2025 K1/K1C/K1 Max (GD32 NOZZLE-K1M) | `!nozzle_mcu:PA10` | stock `filament_sensor_2` |
| **K1C 2025/2026 (CH32V203 NOZZLE-K1M_V11)** | **undocumented — recover via Step 1/2** | Creality remapped it off `PA10`; `PA9`/`PA10` are the UART |
| Mainboard (both) | `PD7` (2025) / `PC15` (pre‑2025) | rear enclosure sensor — you removed this |

Key facts:
- No `mcu:` prefix on a pin => it's the **mainboard**. Toolhead sensor **must** be
  `nozzle_mcu:...`. This single mistake is the whole bug.
- 2025 nozzle reserves `PA10,PA9` for serial (`RESERVE_PINS_serial=PA10,PA9`), so the
  classic `PA10` filament pin is gone and Creality moved the connector to an unpublished GPIO.
- `PA8` (old BLTouch pad) is a fallback guess only; the DXC mates with Creality's stock
  filament connector, whose 2025 pin must be **confirmed** by the Step‑1 read or Step‑2 scan.
- "NOZZLE-K1M" = the K1 **Max** nozzle-board lineage; the 2025 K1C uses this board respun
  with the CH32V203 (RISC-V), which is why generic "K1C" pinouts online don't match.

## Sources
- Pre‑2025 stock wiring (`filament_sensor` mainboard + `filament_sensor_2` on
  `nozzle_mcu:PA10`): `config/K1C_CR4CU220812S12/printer.cfg` (this repo).
- Toolhead sensor must be enabled in Klipper after rooting; port is 5V/GND/SIG:
  Creality Community Forum, "K1 filament runout sensor not pausing" and
  "K1C smart filament detection module".
- Spare toolhead input pins `PA8`/`PA9` (old BLTouch pins), pull‑up syntax
  `^nozzle_mcu:PA8`: Guilouz Creality‑Helper‑Script‑Wiki discussion #495.
- DXC onboard Omron D2F, JST‑MX 1.25 3‑pin, "remove factory sensor" guidance:
  Phaetus / TH3D / FYSETC DXC product + manual pages.
