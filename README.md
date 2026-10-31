# FF_Macros

> **Parts:** the printers, boards, readers and other gear that go with this project are listed at [projects.die-hard.net/gear](https://projects.die-hard.net/gear) (Amazon affiliate links).

Klipper macros for the **Flashforge AD5X** and **Creator 5**, running
[Zmod](https://github.com/ghzserg/zmod) or
[Kiln OS](https://github.com/djvalic/kiln-os).

| Macro file | What it adds |
| :--- | :--- |
| `Chamber_Light.cfg` | Chamber light at 100% while printing, 25% when idle; `CHAMBER_LIGHT PRINT= IDLE= BOOT=` sets and saves the levels |
| `Mesh_Builder.cfg` | `MESH_TEMP_SWEEP`: one bed mesh profile per bed temperature (35-110 °C by default), named the way Zmod's `MESH=` expects |
| `qs_auto_calib.cfg` | `QS_IFS_CALIBRATION_SPEED_ALL`: QuickSwap's IFS speed calibration on every lane in one run (AD5X, Zmod + QuickSwap) |

Each file's header explains its usage and parameters.

## Install

**Kiln OS:** copy the file to `/home/klipper/printer_data/config` and add
an include for it to `local.cfg`, for example:

```
[include chamber_light.cfg]
```

**Zmod:** copy the file to `mod_data` (next to `user.cfg`) and add an
include for it to `mod_data/user.cfg`, which Zmod's `printer.cfg` already
includes.

Then restart Klipper.

## License

GPL-3.0, see [LICENSE](LICENSE).
