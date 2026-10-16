# Fracktal Works printer configuration

Klipper configs for the Fracktal Works printers that run this fork. Captured from the reference unit
(Debian 13 base image, CM4 + Manta M8P, 192.168.0.184) in Oct 2026.

## `templates/` -- the canonical per-model set (version 5.1)

These are the files the ControlCenter OctoPrint plugin ships in its `firmware/` folder
(`octoprint_ControlCenter 1.1.5`), plus the two Penrose files that only exist on the printer.
`printer.cfg` is the **only** file edited per printer: it includes exactly ONE `PRINTER_*.cfg`
and holds that unit's CAN UUIDs.

```
printer.cfg  ->  PRINTER_<model>.cfg  ->  CORE_GCODE_MACROS.cfg      shared macros
                                          BASE_DRAGON.cfg | BASE_TWINDRAGON.cfg   motherboard, kinematics, steppers
                                          T0/T1_FILAMENT_{RUNOUT,JAM}_SENSOR.cfg
                                          MAG_DOOR.cfg, ELECTRONICS_CHAMBER_COOLING.cfg
                                          TOOLHEADS_TD-01_TOOLHEAD0/1.cfg         CAN toolhead boards
                                          DUAL_MATERIAL_BAY_MACROS.cfg            (Dragon 400 V2 only)
```

| Model file | Base | Toolheads |
|---|---|---|
| `PRINTER_DRAGON_400.cfg`, `_400_V2`, `_500` | BASE_DRAGON | 1 |
| `PRINTER_VOLTERRA_ALF.cfg` | BASE_DRAGON | 1 |
| `PRINTER_TWINDRAGON_400_V1/_V2`, `_600_V1/_V2`, `_600x300` (IDEX) | BASE_TWINDRAGON | 2 |
| `PRINTER_PENROSE_SINGLE/_DUAL.cfg` | self-contained (older style) | 1 / 2 |

`printer.cfg` also lists `PRINTER_TWINDRAGON_300` and `PRINTER_DRAGON_700` (commented out): those files do not exist yet.

**Per printer you must set:** the one `[include PRINTER_*.cfg]` and every `canbus_uuid` (`XXXXXXXXXXX` in the template).
Find the real UUIDs with `~/klippy-env/bin/python ~/klipper_IDEX/scripts/canbus_query.py can0`. A wrong or copied UUID shows up
as `mcu 'mcu': Timeout on connect` in `klippy.log`. The template's trailing `#*# z_offset = -0.15` is a stray SAVE_CONFIG value
from whoever last saved it, not a recommendation.

## `reference-unit-184/` -- one real printer's live config (snapshot, NOT a template)

What Klipper was actually loading from `~/printer_data/config/` on the reference unit: an older deploy (`printer.cfg` Version 3.8, mostly
May 2026) with this machine's tuning (e.g. `PRINTER_DRAGON_400.cfg` `position_max: 418`, `ptfe_tube_length: 1500`, resonance tester disabled)
and its calibration in the `SAVE_CONFIG` block (bed mesh, `z_offset -0.7`). Its `canbus_uuid`s (`f658b2c04408`, `33ff7456c174`) do **not**
match any board currently on that unit's CAN bus. Use it to see how a tuned machine differs from the templates, not as a source of truth.

## Deliberately not included

* `variables.cfg` -- `save_variables` runtime state, unique per printer.
* `printer-YYYYMMDD_HHMMSS.cfg` -- ~1,480 automatic backups; `calibration_data_*.csv` -- measurement output.

## Line endings

Files are stored with LF. The copies on the printer were a mix (some CRLF from a Windows-side deploy); Klipper reads both.
