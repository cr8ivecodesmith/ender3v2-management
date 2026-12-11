# Set up PrusaSlicer on Windows or Mac

PrusaSlicer turns a model into a `.gcode` file. You can print that file from the printer's own microSD card or upload it through OctoPrint. You don't need to connect PrusaSlicer to the printer or the network.

For a first-time slicing walkthrough, start with [Prepare your model](../tutorials/slice-your-first-model.md). This page retains detailed setup, manual recreation and the one-time technical checks required before printing.

## Install PrusaSlicer

Use a [current stable PrusaSlicer release](https://github.com/prusa3d/PrusaSlicer/releases/latest) that supports your computer. **PrusaSlicer 2.9.2** is the version that produced the original presets. If a newer version reports substitutions on import or slices differently, use the [official 2.9.2 release](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.2) as the matching-version fallback, provided it runs on your OS. Older versions are not verified with these presets.

- **Windows (x64):** [Download PrusaSlicer 2.9.2 for Windows (.zip)](https://github.com/prusa3d/PrusaSlicer/releases/download/version_2.9.2/PrusaSlicer-2.9.2-win64.zip). Extract the entire ZIP to a folder and run `prusa-slicer.exe` from that folder.
- **Mac (Intel and Apple silicon):** [Download PrusaSlicer 2.9.2 for Mac (.dmg)](https://github.com/prusa3d/PrusaSlicer/releases/download/version_2.9.2/PrusaSlicer-2.9.2-macos-universal.dmg). Open the disk image and drag PrusaSlicer into Applications.

## Option 1: Import the three presets

1. If you already have custom presets, back them up with **File → Export → Export Config Bundle** and keep that backup private.
2. Download the [handover bundle](../../profiles/prusaslicer/ender3v2-ubl-pla-plus.ini) as a plain `.ini` file. On GitHub, use **Download raw file** on the file page.
3. In PrusaSlicer, choose **File → Import → Import Config Bundle** and select the file. In the Plater, select the printer first, then the print and filament presets:
   - **Printer:** `Ender 3 V2 - MRiscoC UBL - 0.4 mm`
   - **Print Settings:** `Ender 3 V2 - 0.20 mm Normal`
   - **Filament:** `Ender 3 V2 - eSUN PLA+`
4. Check the settings below and follow [Before you print](#before-you-print). If import fails or you want to undo it, reselect your previous presets. Remove the three imported user presets by name if you no longer want them.

## Option 2: Recreate the settings by hand

In the Configuration Wizard, add a Creality Ender-3 V2 with a 0.4 mm nozzle. Use **Expert** mode to see all fields. Edit and save separate user copies of the printer, print and filament presets using the save button next to each preset name. If you already have an Ender preset, make copies before changing it.

| Where | Setting | Handover value |
| --- | --- | --- |
| Printer Settings → General | G-code flavor, max print height, slicer Z offset | Marlin 2, 250 mm, 0 mm. Calibrate the actual nozzle height on the printer. |
| Printer Settings → General → Bed shape | Rectangular size and origin | 228 × 225 mm; origin X −2, Y 0. The exported polygon spans X 2–230 and Y 0–225 mm. Confirm usable bounds before using them. |
| Printer Settings → General / Extruder 1 | Extruders, extrusion mode, nozzle | One extruder, relative E distances, 0.4 mm nozzle. |
| Printer Settings → Extruder 1 | Base retraction | 5 mm at 60 mm/s. The PLA+ preset overrides these values. |
| Print Settings → Layers and perimeters | Layer height / first layer; perimeters; solid layers | 0.20 / 0.20 mm; 2 perimeters; 3 top and 3 bottom solid layers. |
| Print Settings → Infill / Support material | Infill; supports | 15% gyroid; supports off for the baseline. |
| Print Settings → Speed | First layer / perimeters / external perimeters / travel | 20 / 50 / 25 / 100 mm/s. |
| Filament Settings → Filament | Filament diameter; nozzle; bed | 1.75 mm; 215 °C first layer then 205 °C; bed 60 °C throughout. These values are for the source eSUN PLA+ spool; check yours. |
| Filament Settings → Cooling / Filament Overrides | Fan; retraction overrides | Fan off for the first 2 layers, then 100%; retract 6 mm at 40 mm/s, 0.16 mm lift above Z 0.2 mm (remaining behavior follows the printer preset). |

The table covers the main settings. For a closer reproduction, use the [bundle](../../profiles/prusaslicer/ender3v2-ubl-pla-plus.ini) as a reference for the remaining settings in each section. In particular, under **Printer Settings → Custom G-code**, use the `start_gcode`, `end_gcode`, `before_layer_gcode`, and `layer_gcode` values from the `[printer:…]` section only after checking the prerequisites below. Copy the value after `=`, replacing each literal `\n` with a line break. Leave post-processing scripts blank under **Print Settings → Output options**.

## Before you print

1. Confirm the owner-reported 0.4 mm brass nozzle, actual travel and clearance over the installed magnetic PEI plate (including its edges, tabs and any obstructions), and the [printer's firmware](../reference/printer-firmware.md). The exported rectangle is a slicer setting, not a measurement. The start script purges at **X 0.5 and X 1, outside that rectangle**; verify those positions and the path from Y 10 to Y 190 on the actual bed. If they aren't clear and on the surface, get the purge path corrected before running a print. The end script presents the bed at X 5, Y 170; check that path too.
2. After transport, [create a fresh mesh](../tutorials/prepare-your-printer.md#run-automatic-bed-leveling) and check the existing nozzle height. Leave the bed adjustment knobs alone unless [mechanical alignment needs attention](operate-printer.md#maintain-bed-alignment-and-nozzle-height). Save a valid UBL mesh to **slot 0** and verify it can be loaded. The start script homes (`G28`), loads slot 0 (`G29 L0`), and enables leveling (`M420 S1 Z2`, `G29 A`); it does not probe a new mesh. Review the inherited motion commands `M201`–`M205` against the actual firmware settings before use: they apply limits at print time even though the slicer's machine-limit setting is “time estimate only.”
3. Slice a small, flat model and inspect the layer preview. Export plain `.gcode` and open it in a text editor to confirm the expected temperatures and that mesh loading and activation follow homing. Then follow the [direct-print guide](operate-printer.md) or [OctoPrint guide](operate-octoprint.md) for a supervised test. Stay with the printer through homing and the first layer; stop if heating or motion looks abnormal.

## Scope of the bundle

The three presets come from the active print, filament, and printer selections in the 2.9.2 export. They include the original custom printer G-code but omit personal names, host settings, profile inheritance, VM paths, and the local header/thumbnail post-processing hook. The slicer's own PNG thumbnail setting is retained; thumbnail display and exact output from the old hook are not part of this baseline. Set up any OctoPrint connection separately, or just upload the exported file in your browser.

The reference version and download assets are confirmed. Import on Windows and Mac and a supervised print from the portable bundle still need to be verified.
