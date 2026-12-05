# Getting started with the Ender 3 V2

You can use this printer without installing new firmware, setting up a server, or learning Linux. Start with a small supervised print. The goal is to understand the basic workflow before exploring additional features.

## Meet the system

- **Ender 3 V2:** the machine that heats filament and moves the nozzle and bed to build a part. Its display and rotary knob run the printer's own firmware.
- **Professional Firmware (MRiscoC):** the software on the printer controller. It handles motion, heating, probing, and printing from the printer's microSD card. See the [firmware reference](../reference/printer-firmware.md).
- **Raspberry Pi Zero 2 W with OctoPi:** an optional separate computer connected to the printer by USB. OctoPrint provides a browser interface for sending jobs and monitoring the printer. See the [print server reference](../reference/print-server.md).
- **Slicer:** software on your own computer that converts a 3D model (for example, STL or 3MF) into G-code, the instructions the printer executes. Neither the printer firmware nor OctoPrint replaces the normal slicer workflow.

The printer's microSD card carries print files; the Pi's microSD card contains its operating system. They are not interchangeable.

## Choose how to operate

| If you want to… | Start here |
| --- | --- |
| Print without Wi-Fi or the Raspberry Pi | [Operate the printer directly](../how-to/operate-printer.md) |
| Upload files and monitor a print from a browser on the local network | [Operate OctoPrint](../how-to/operate-octoprint.md) |
| Connect OctoPi to a new household network | [Change Wi-Fi](../how-to/change-wifi.md) |
| Diagnose an unreachable OctoPi | [Network recovery](../runbooks/recover-print-server-network.md) |

Either printing route uses the same printer, material, calibration, and slicer profile. Use one interface to start and control a job; do not start a second job from the other interface.

## Prepare for a first print

1. Set the printer on a stable, level, nonflammable surface with clear space for bed travel and adequate ventilation. With power disconnected, check for loose connections, damaged cables, obstructions, or obvious transport damage. Check that the power supply's voltage selection matches the local mains before powering on. If anything looks damaged or uncertain, seek help rather than power it up.
2. Inspect the build surface and probe. Transport can change alignment. Follow the [direct-operation guide](../how-to/operate-printer.md#prepare-the-bed-and-nozzle) to check tramming, nozzle height and the leveling mesh. Do not assume the saved calibration remains correct.
3. Choose a known filament such as PLA and follow the spool's recommended temperatures. Load it using the [filament instructions](../how-to/operate-printer.md#load-or-unload-filament). Keep fingers away from the hot nozzle, heater block, and moving parts.
4. Install a slicer such as [PrusaSlicer](https://www.prusa3d.com/page/prusaslicer_424/) or [UltiMaker Cura](https://ultimaker.com/software/ultimaker-cura/). Start with an Ender 3 V2 profile; verify the actual nozzle diameter, printable area, material temperatures and UBL-compatible start G-code against the [firmware reference](../reference/printer-firmware.md). A standard profile is a starting point, not proof that it matches every modification. Do not enlarge the printable area just because the firmware reports a larger bed size.
5. Choose a small, simple model with a flat base. Import it, slice it, inspect the layer preview and export the G-code. Use freshly sliced files for your actual configuration rather than running unknown downloaded G-code.
6. Follow the direct-print or OctoPrint guide above. Stay physically present, especially during homing and the first layer. Stop if the nozzle scrapes the bed, the part comes loose, or heating or motion looks abnormal.

A successful first print is a part that adheres, completes normally, and can be removed after cooling. If it fails, observe where it failed before adjusting settings. Avoid changing multiple variables at once.

## What to expect from the handover

The [firmware reference](../reference/printer-firmware.md#verification-status) and [print server reference](../reference/print-server.md#verification-status) record the known state as of December 2026. A full print was not verified during recommissioning. The legacy Pi software also needs eventual modernization; it is not required to print directly from the printer. Keep it on a trusted local network with no public access.

## Getting help

Use the repository with any AI assistant, or follow it independently. For example, give the assistant the relevant guide and ask:

> Help me prepare my first print using this repository. Explain each step in plain language, ask me what I observe on the machine, and help me diagnose problems one at a time. Use the documented versions and do not assume I have newer firmware. Do not suggest upgrades or configuration changes unless they address a real problem.

Share symptoms, the current firmware version, material, slicer profile, and relevant observations. Do not share passwords, API keys, private backups or raw configuration containing credentials. An assistant cannot confirm a physical result that you have not observed. Keep heating and movement under your supervision.

Once you have a working routine, the [firmware reference](../reference/printer-firmware.md) and [OctoPrint guide](../how-to/operate-octoprint.md) are useful starting points for exploring more capabilities.
