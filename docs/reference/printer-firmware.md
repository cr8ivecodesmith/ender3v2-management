# Printer hardware and firmware

This is the printer-side configuration at handover, as distinct from the [Raspberry Pi print server](print-server.md).

## Installed baseline

| Component | Configuration |
| --- | --- |
| Printer | Creality Ender 3 V2 |
| Bed-leveling hardware | Added automatic bed-leveling probe; exact model unconfirmed |
| Bed mounting | Silicone spacers in place of the original springs; adjustment knobs retained |
| Build surface | Creality removable magnetic PEI build plate; exact model and surface finish unconfirmed |
| Extrusion system | Original Bowden extrusion system and original tube |
| Hotend and nozzle | Original hotend; 0.4 mm brass nozzle |
| Other hardware | Otherwise stock, as reported by the previous owner |
| Firmware | MRiscoC Professional Firmware, version shown as `2.1.3 MRiscoC` |
| Build | `20230522 - 20:57` (May 22, 2023) |
| Machine name | `Ender3V2-422-BLTUBL-MPC` |
| Controller target | Creality 4.2.2, inferred from the firmware name; physical board and MCU not independently inspected |
| Leveling | Probe-enabled Unified Bed Leveling (UBL), indicated by `BLTUBL`; automatic probing and mesh creation confirmed |
| Hotend temperature regulation | Model Predictive Control (MPC), indicated by the build name |
| Dimensions displayed | 235 × 235 × 250 mm; not a measurement of the usable print area |
| Z-offset displayed | −2.91 mm, recorded before transfer; not a recommended value to copy |

The version, build, machine name, dimensions and Z-offset were read from the printer's Info Screen. The controller name identifies the firmware target, not proof of the exact installed MCU, display model, probe model, or thermistor. The mechanical configuration above is separately reported by the previous owner (December 11, 2026), not established by the firmware screen. Check the physical hardware if a change depends on its exact details.

## Supporting equipment

An eSUN eBOX Lite was included at handover, configured by the previous owner to sit on top of the Ender 3 V2 and serve as its enclosed spool holder. Filament feeds from its outlet to the original Bowden extruder. The manufacturer documents three heating levels and a countdown timer; PLA/PLA+ uses level 1. Heating is optional when printing already-dry filament. The precise mount design, feed orientation and physical condition after transport have not been independently verified. See [filament care](../how-to/care-for-filament.md) and the [manufacturer's product page](https://www.esun3d.com/ebox-lite) for operating guidance and limitations.

Reusable filament vacuum bags and a USB vacuum pump were supplied for storing inactive spools, including the active spool when the printer will be idle for a while. The bag and pump models are not recorded. See [filament storage](../how-to/care-for-filament.md#store-between-prints) for the recommended workflow.

A voltage regulator (AVR) was supplied for printer mains power to help mitigate voltage fluctuations. Its exact model, input/output voltage range, continuous rating and protective features are not recorded or independently verified. Check its label before use; it is not a UPS and does not guarantee uninterrupted printing. See [power setup](../how-to/operate-printer.md#connect-the-voltage-regulator).

A 100 g pack of eSUN cleaning filament was also supplied for occasional nozzle purging and maintenance. It is not a material for printing models. See [nozzle cleaning](../how-to/operate-printer.md#use-cleaning-filament-when-needed).

The original printer toolkit was included at handover. A copper nozzle-cleaning brush and cloth gloves were also recalled by the previous owner but their presence should be confirmed. See [maintenance tools](../how-to/operate-printer.md#use-the-printer-maintenance-tools). A dedicated clean plate cloth and separate dust cloth, cutters, long-nose pliers, craft knife, sanding supplies and eye protection are useful additions, not confirmed supplied items.

### Tools and spare parts for future repairs

Keep these supplied items together so you can find them when needed. They are not installed upgrades or parts that need to be replaced before printing.

| Item | Intended use |
| --- | --- |
| Nozzle cleaning pin | Clear small obstructions in the nozzle opening. Check that the pin fits the 0.4 mm nozzle. |
| Harder POM (polyoxymethylene) V-roller(s) | Spare wheels for the Y-axis bed carriage if the existing rollers wear out. Check the quantity, dimensions and fit before replacement. |
| PTFE tube cutter | Make clean, square cuts in filament tubing. |
| Black PTFE (Teflon) tubing, 2 m | Intended spare for the main Bowden tube between the extruder and hotend. Verify its dimensions and temperature rating before installation. |
| Regular PTFE tubing, 2 m | Spare filament guide tubing, such as the guide from the eBOX Lite, where its dimensions fit. Do not assume it is suitable for the hotend. |

See [using the spare parts](../how-to/operate-printer.md#use-the-spare-parts-when-needed). These items were reported supplied by the previous owner; the roller count, exact tubing dimensions, grades and temperature ratings are not recorded.

## What the upgrades mean in practice

- The probe measures the bed; the firmware uses the saved UBL mesh to compensate for small variations. It does not physically turn the leveling knobs or set the correct nozzle height by itself.
- Silicone spacers help the bed retain its mechanical alignment, so routine adjustment should be less frequent when the setup is stable. Check the bed after transport and build a fresh mesh, but reserve mechanical tramming for evidence of misalignment.
- The removable magnetic PEI surface is suitable for starting with PLA. Keep it clean, seated flat, and free of debris underneath. After a print, let it cool to room temperature, remove the sheet and gently flex it if designed to flex. Do not pry against the printer or scrape the coating.
- The original Bowden tube, hotend and brass nozzle are a sensible PLA/PLA+ baseline. Do not assume an all-metal hotend, upgraded temperature capability or an abrasion-resistant nozzle. Check actual hotend and tube limits before investigating hotter materials, and avoid abrasive filled filaments on the brass nozzle.

See [automatic bed leveling](../tutorials/prepare-your-printer.md#run-automatic-bed-leveling), [bed alignment maintenance](../how-to/operate-printer.md#maintain-bed-alignment-and-nozzle-height) and [PEI care](../how-to/operate-printer.md#care-for-the-magnetic-pei-plate) for practical instructions.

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

Baseline checks on 2026-12-04, supplemented by owner-reported hardware details on 2026-12-11:

- Info Screen: version and configuration identifiers observed.
- Automatic bed leveling and mesh creation: confirmed by the previous owner.
- Complete print, first-layer quality after transport, mesh reuse, and individual menu features: not verified during recommissioning.
- The probe upgrade, silicone spacers, magnetic PEI plate, original Bowden tube and hotend, and 0.4 mm brass nozzle are owner-reported; exact probe model, plate finish, component condition and controller details remain unverified.

## Upstream references

Start with the matching release, then use the wiki for concepts and guidance. The wiki is maintained over time and may include options introduced after May 2023.

- [May 2023 Professional Firmware release (20230522)](https://github.com/mriscoc/Ender3V2S1/releases/tag/20230522) and [release discussion](https://github.com/mriscoc/Ender3V2S1/discussions/923)
- [Special firmware configurations](https://github.com/mriscoc/Special_Configurations) — relevant to variant-specific builds such as MPC; not confirmation of an exact downloadable replacement binary.
- [Professional Firmware wiki](https://github.com/mriscoc/Ender3V2S1/wiki)
- [Calibration guide](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides), [bed tramming](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu), [UBL](https://github.com/mriscoc/Ender3V2S1/wiki/UBL-versions), and [mesh leveling](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu)
- [Marlin MPC explanation](https://marlinfw.org/docs/features/model_predictive_control.html)

**Keep the installed firmware.** The May 2023 MRiscoC build already provides the capabilities needed for the supplied printing workflow. Do not download or flash a newer build, use OctoPrint's Firmware Updater, or reset the printer to defaults as part of routine use or troubleshooting. A firmware change is an advanced repair or maintenance task for an experienced person, not a beginner activity. If it becomes necessary, first identify the actual controller and MCU, display, probe, hotend and other modifications, preserve the current settings and establish a recovery path. The exact original firmware binary and complete EEPROM export have not been archived here, so a reliable firmware rollback cannot currently be assumed. Backing up the Pi card does not back up the printer controller's firmware or EEPROM.

[Operate the printer directly](../how-to/operate-printer.md) · [Operate through OctoPrint](../how-to/operate-octoprint.md)
