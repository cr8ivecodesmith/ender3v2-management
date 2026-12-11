# Printer hardware and firmware

This is the printer-side configuration at handover, as distinct from the [Raspberry Pi print server](print-server.md).

## Installed baseline

| Component | Configuration |
| --- | --- |
| Printer | Creality Ender 3 V2 |
| Firmware | MRiscoC Professional Firmware, version shown as `2.1.3 MRiscoC` |
| Build | `20230522 - 20:57` (May 22, 2023) |
| Machine name | `Ender3V2-422-BLTUBL-MPC` |
| Controller target | Creality 4.2.2, inferred from the firmware name; physical board and MCU not independently inspected |
| Leveling | Probe-enabled Unified Bed Leveling (UBL), indicated by `BLTUBL`; automatic probing and mesh creation confirmed |
| Hotend temperature regulation | Model Predictive Control (MPC), indicated by the build name |
| Dimensions displayed | 235 × 235 × 250 mm; not a measurement of the usable print area |
| Z-offset displayed | −2.91 mm, recorded before transfer; not a recommended value to copy |

The version, build, machine name, dimensions and Z-offset were read from the printer's Info Screen. The controller name identifies the firmware target, not proof of the exact installed MCU, display model, probe model, or thermistor. Nozzle diameter and other mechanical modifications are not established by this screen. Check the physical hardware if a change depends on those details.

## What the firmware does

The printer can operate through its display and rotary knob with no network or print server. The firmware controls movement, heating, filament extrusion, and bed compensation. Its menu families include preparation, control, advanced configuration and printing; exact labels may differ between builds.

| Capability | What it is useful for |
| --- | --- |
| Homing and movement | Establish a known position and check movement before printing. |
| Preheat and filament management | Prepare the nozzle and bed for a chosen material; assist loading and unloading where the menus are present. |
| Probe-assisted bed tramming | Align the bed mechanically using its adjustment knobs and probe measurements. |
| Z-offset adjustment | Set the nozzle's printing height relative to the probe's trigger point. |
| UBL | Measure surface variation and apply small Z corrections while printing. Meshes can be stored and reused. |
| MPC | Regulate hotend temperature using a thermal model rather than conventional hotend PID. It does not require routine tuning for a working printer. |
| Persistent settings | Store supported configuration changes in EEPROM (nonvolatile memory). Mesh data and ordinary settings are distinct; verify both when needed. |
| SD printing | Run a prepared G-code file from the printer's own card. |

## Slicer compatibility

The slicer must match the actual printer, including extrusion hardware, nozzle diameter, material, and verified usable build area. The firmware-reported bed size is not a reason to increase the slicer profile's bounds.

See [Set up PrusaSlicer](../how-to/set-up-prusaslicer.md) for the handover preset, its slot-0 mesh requirement, and setup on Windows and Mac.

This installation uses UBL, not ordinary bilinear ABL. A valid mesh must be available and leveling enabled when printing. The upstream mesh documentation explains that homing disables leveling and that UBL activation (`G29 A` or supported `M420 S1`) belongs after the last homing operation in the start G-code. A saved mesh must be loaded if it is not already in memory. Review the [mesh documentation](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu) and [slicer scripts](https://github.com/mriscoc/Ender3V2S1/wiki/Slicer-G-code-Scripts) against the installed build before changing start G-code. Do not paste entire scripts from newer firmware or different hardware without checking them. A bare `G29` intended for another leveling system is not a substitute for an appropriate UBL workflow.

## Verification status

Baseline as of 2026-12-04:

- Info Screen: version and configuration identifiers observed.
- Automatic bed leveling and mesh creation: confirmed by the previous owner.
- Complete print, first-layer quality after transport, mesh reuse, and individual menu features: not verified during recommissioning.
- Exact hardware details not shown in the firmware information remain unconfirmed.

## Upstream references

Start with the matching release, then use the wiki for concepts and guidance. The wiki is maintained over time and may include options introduced after May 2023.

- [May 2023 Professional Firmware release (20230522)](https://github.com/mriscoc/Ender3V2S1/releases/tag/20230522) and [release discussion](https://github.com/mriscoc/Ender3V2S1/discussions/923)
- [Special firmware configurations](https://github.com/mriscoc/Special_Configurations) — relevant to variant-specific builds such as MPC; not confirmation of an exact downloadable replacement binary.
- [Professional Firmware wiki](https://github.com/mriscoc/Ender3V2S1/wiki)
- [Calibration guide](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides), [bed tramming](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu), [UBL](https://github.com/mriscoc/Ender3V2S1/wiki/UBL-versions), and [mesh leveling](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu)
- [Marlin MPC explanation](https://marlinfw.org/docs/features/model_predictive_control.html)

There is no need to flash a different firmware just to use the printer. Before any future firmware change, identify the actual controller and MCU, display, probe, hotend and other modifications, preserve the current settings and establish a recovery path. The exact original firmware binary and complete EEPROM export have not been archived here.

[Operate the printer directly](../how-to/operate-printer.md) · [Operate through OctoPrint](../how-to/operate-octoprint.md)
