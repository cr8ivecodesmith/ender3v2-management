# Operate the printer directly

Use the printer's screen, knob and printer-side microSD card. OctoPi is optional. This guide is for the [May 2023 Professional Firmware UBL build](../reference/printer-firmware.md); menu names below are navigation cues from upstream documentation, not a tested transcript of every installed menu.

New to 3D printing? Start with [Get the printer ready](../tutorials/prepare-your-printer.md) and [Make your first print](../tutorials/make-your-first-print.md). This page is the detailed task reference.

## Find your way around the screen

Turn the knob to highlight a choice; press to select. Use Back to return. The main screen shows current/target nozzle and bed temperatures, speed, fan and Z-offset. A question mark for an axis position means its position is not established.

| Menu or control | Typical purpose |
| --- | --- |
| Print | Select a prepared file on the printer's microSD card. |
| Prepare | Home axes, move, preheat, manage filament, tram or level the bed. |
| Control | Temperature and motion settings, saving configuration and other controls. |
| Advanced | Probe and physical settings, mesh management and temperature-control tuning. |
| Tune / print controls | Adjust supported print parameters, pause or stop the active job. |
| Info | Identify firmware version and machine name. |

Do not experiment with advanced motion limits, steps, probe offsets or heater settings just to get started.

## Prepare the bed and nozzle

This printer has silicone bed spacers instead of springs, a removable magnetic PEI plate and an automatic leveling probe. The spacers help preserve alignment; check rather than adjust the knobs unnecessarily. Tramming, the leveling mesh and Z-offset are three different things: tramming makes the bed and nozzle travel approximately parallel; the mesh compensates for remaining surface variation; Z-offset establishes the nozzle height. None replaces the others.

1. With the machine idle and cool, clear the bed, check that the PEI plate sits flat on its magnetic base, remove debris underneath and clean it as described below. Ensure the probe can deploy without hitting anything. Keep hands and tools away from moving parts.
2. Use **Prepare → Auto Home**. Observe movement and probing. Stop immediately if the probe fails to deploy, a motor binds, or the nozzle approaches the bed without stopping.
3. For calibration at printing conditions, use the appropriate preheat and wait for temperatures to stabilize. Treat the nozzle and bed as hot even if you are not yet printing. Keep the nozzle tip free of filament residue using safe tools.
4. Use **Prepare → Bed Tramming** and the assisted wizard if available. Follow the displayed corner measurements and adjust the corresponding knobs only while movement is stopped. Repeat until the bed is reasonably aligned; do not force knobs against their limits.
5. Use the Z Probe Wizard / Z-offset adjustment to check the nozzle gap using the upstream calibration procedure. Make small adjustments, never drive the nozzle into the surface, and store the setting when appropriate. The recorded offset is historical, not a universal target. Check the first layer to confirm the actual gap.
6. Use the probe auto-leveling or mesh-building option (the mesh menu may be under Advanced). Watch the probing process; do not interfere with the probe. Inspect the completed mesh for failed measurements or large unexpected variation. Save a valid mesh to slot 0 for the supplied slicer profile, preserving other slots when possible. Verify that slot 0 can be loaded.
7. Ensure a valid mesh will be loaded and activated for printing using the [UBL and slicer notes](../reference/printer-firmware.md#slicer-compatibility). Saving a mesh does not by itself guarantee it is active after homing.

For more detailed instructions and illustrations, use the upstream [calibration guide](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides), [tramming guide](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu), and [mesh guide](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu). Their menus may reflect newer firmware. If a step differs, stop and check the installed version rather than guessing.

## Care for the magnetic PEI plate

For ordinary PLA prints, a clean PEI surface and correct nozzle height are a good starting point; additional adhesives are usually unnecessary.

- Handle the cool plate by the edges. Check that both the plate and magnetic base are free of debris, and reinstall it flat.
- When cleaning is needed, use the plate manufacturer's recommended cleaner. A gentle wash of the removable plate with mild dish soap and warm water, followed by a thorough rinse and drying, is useful for oily residue if compatible with its coating. Keep water off the printer and magnetic base. Avoid abrasive tools, harsh solvents and touching the cleaned surface.
- After printing, allow the plate to cool to room temperature. Lift the plate from the magnetic base and gently flex it if it is designed to flex. Do not bend it sharply, pry against the bed or scrape the PEI coating. If a print stays stuck, stop and investigate rather than forcing it.
- Recheck the nozzle gap and mesh after changing to a different build plate or if the plate or magnetic base has shifted or become damaged.

The exact plate brand and PEI finish are not recorded. Other materials can adhere too strongly to some PEI finishes; check compatibility before branching beyond PLA. For general principles, see [Prusa's print surface preparation](https://help.prusa3d.com/article/print-surface-preparation_686951) and [first-layer guidance](https://help.prusa3d.com/article/first-layer-issues_1804). These describe Prusa sheets, not the exact installed plate.

## Load or unload filament

1. With the printer idle, raise the nozzle clear of the bed using the movement controls after homing, if needed.
2. Preheat to the temperature appropriate to the actual filament and hotend. Do not force cold filament through the nozzle.
3. For loading, trim the filament end, guide it into the extruder, and feed it through the filament path. Use the extruder's release lever where applicable or the firmware's load/extrude function if available. Continue gently until material flows from the nozzle. Stop if the extruder clicks repeatedly, material does not feed, or the path is obstructed.
4. For unloading, heat for the installed material and use the unload function or release the extruder and gently withdraw the filament while hot. Secure the loose end to the spool.
5. Remove loose extruded material with suitable tools, keeping clear of hot and moving components. If not printing, turn off the heaters and allow the hotend to cool with cooling fans operating.

The exact feed path and available filament menus depend on the hardware. Do not disassemble the hotend or apply force to a blockage as part of ordinary loading.

## Print from the printer microSD card

1. Slice a small model for the actual printer as described in [Getting started](../tutorials/getting-started.md#prepare-for-a-first-print).
2. Save the resulting G-code to the printer's compatible FAT-formatted microSD card. Use a short, simple filename; safely eject the card from the computer. Do not use or format the Pi's system card.
3. With no other job running, insert the card in the printer's accessible print-file slot. Select the file from **Print**, check the name, and confirm. If the Pi is connected, make sure OctoPrint is idle and is not sending commands.
4. Stay at the printer while it homes, heats and begins the first layer. Look for smooth motion and adhesion without scraping or dragging filament. Use Pause only when intending to resume; use Stop/Cancel for a failed job. If unsafe heating or motion cannot be stopped with controls, use the physical power switch.
5. After completion, verify heating has stopped, allow the PEI plate and part to cool, and follow [PEI plate care](#care-for-the-magnetic-pei-plate) to remove the part without prying against the bed.

A successful print does not require the Raspberry Pi, a browser, or any plugin. For browser-based printing, see [Operate OctoPrint](operate-octoprint.md).

## Save settings and maintain the baseline

Store only deliberate changes that you have verified. Keep a record of changed settings; do not reset to defaults to troubleshoot an unrelated problem. UBL meshes have their own save/load operations. Temperature autotuning, motion tuning and firmware flashing are separate maintenance activities, not first-print prerequisites.
