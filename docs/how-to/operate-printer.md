# Operate the printer directly

Use the printer's screen, knob and printer-side microSD card. OctoPi is optional. This guide is for the [May 2023 Professional Firmware UBL build](../reference/printer-firmware.md); menu names below are navigation cues from upstream documentation, not a tested transcript of every installed menu.

New to 3D printing? Start with [Get the printer ready](../tutorials/prepare-your-printer.md) and [Make your first print](../tutorials/make-your-first-print.md). This page is the detailed task reference.

## Connect the voltage regulator

Use the supplied automatic voltage regulator (AVR) to power the printer during normal use, including long prints. It can help reduce interruptions caused by voltage variations within its operating range, but it does not supply backup energy during a blackout. It cannot guarantee a print will finish.

- With everything switched off, check the AVR label and instructions. Its input must match local mains, its output must match the printer's input-voltage selector, and its continuous wattage/VA ratings must be appropriate for the printer's maximum electrical load. If unsure, ask someone qualified before connecting it.
- Plug the AVR into a suitable grounded wall outlet, and the printer into the AVR's correctly rated output. Keep the grounding connection intact. Provide ventilation and do not overload or daisy-chain power devices.
- Do not assume there is enough capacity for the dryer, Raspberry Pi or other devices as well. Check their ratings and the combined load first. Keep cables clear of moving parts.
- If the AVR repeatedly trips, becomes unusually hot, smells burnt or the printer restarts, stop using it and investigate safely. Do not bypass safety features or open mains-powered equipment.

If power fails during printing, the AVR cannot keep the printer running. Treat any firmware power-loss recovery feature as unverified; inspect the cooled print and machine before attempting to resume. For actual battery backup, a suitably rated UPS is a separate consideration.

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

For normal first-print preparation, follow [Run automatic bed leveling](../tutorials/prepare-your-printer.md#run-automatic-bed-leveling) to build and save a valid UBL mesh in slot 0. Check the existing nozzle height before printing. The supplied profile loads and activates this mesh after homing; it does not create a mesh itself. You can reuse the mesh while the bed and nozzle configuration remain stable.

There is no need to routinely adjust the bed knobs. The following procedures are for checking or maintaining the printer when necessary.

## Maintain bed alignment and nozzle height

Tramming, the leveling mesh and Z-offset are three different things: tramming makes the bed and nozzle travel approximately parallel; the mesh compensates for remaining surface variation; Z-offset establishes the nozzle height. None replaces the others.

### Tram the bed when needed

The silicone spacers help preserve mechanical alignment. Investigate tramming if the bed is visibly tilted, mesh readings show large variation across the bed, or first-layer issues persist after checking cleanliness, mesh and nozzle height. Do not turn knobs simply because you are preparing a print. If the bed is loose or damaged, resolve that problem first.

1. With the machine idle and cool, check that the PEI plate sits flat and the probe can deploy unobstructed. Keep hands and tools away from moving parts.
2. Use **Prepare → Auto Home** and watch the probe. Stop immediately if the probe fails to deploy, a motor binds, or the nozzle approaches the bed without stopping.
3. For calibration at printing conditions, use the appropriate preheat and wait for temperatures to stabilize. Treat the bed and nozzle as hot; keep the nozzle tip free of filament residue with suitable tools.
4. Find **Prepare → Bed Tramming** and the assisted wizard if available. Follow the displayed corner measurements. Adjust the corresponding knobs only while movement is stopped, and only as needed. Repeat until the bed is reasonably aligned; do not force knobs against their limits.
5. Recheck the nozzle height and rebuild and save the mesh in slot 0 using the [automatic leveling tutorial](../tutorials/prepare-your-printer.md#run-automatic-bed-leveling). Verify that slot 0 can be loaded.

### Check nozzle height

With the printer idle, follow the version-appropriate Z Probe Wizard / Z-offset check to confirm the existing nozzle gap. Only adjust it if needed, using small changes; never drive the nozzle into the surface. The recorded historical offset is not a value to copy. Store deliberate changes and confirm the result during a supervised first layer. If safe clearance is uncertain, do not start printing until it is checked.

For illustrations, see the upstream [calibration guide](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides), [tramming guide](https://github.com/mriscoc/Ender3V2S1/wiki/Bed-tramming-menu), and [mesh guide](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu). Their menus may reflect newer firmware. If a step differs, stop and check the installed version rather than guessing.

## Care for the magnetic PEI plate

For ordinary PLA prints, a clean PEI surface and correct nozzle height are a good starting point; additional adhesives are usually unnecessary.

- Handle the cool plate by the edges. Clean cloth gloves can help avoid transferring oils; do not use dirty gloves or assume ordinary cloth gloves protect against hot surfaces. Check that both the plate and magnetic base are free of debris, and reinstall it flat.
- When cleaning is needed, use the plate manufacturer's recommended cleaner. A gentle wash of the removable plate with mild dish soap and warm water, followed by a thorough rinse and drying, is useful for oily residue if compatible with its coating. Keep water off the printer and magnetic base. Avoid abrasive tools, harsh solvents and touching the cleaned surface.
- After printing, allow the plate to cool to room temperature. Lift the plate from the magnetic base and gently flex it if it is designed to flex. Do not bend it sharply, pry against the bed or scrape the PEI coating. If a print stays stuck, stop and investigate rather than forcing it.
- Recheck the nozzle gap and mesh after changing to a different build plate or if the plate or magnetic base has shifted or become damaged.

The plate is Creality-branded; its exact model and PEI finish are not recorded. See [Creality's bed-cleaning guidance](https://www.creality.com/blog/how-to-clean-a-3d-print-bed) for general care, not instructions to replace the already-installed plate. Other materials can adhere too strongly to some PEI finishes; check compatibility before branching beyond PLA. For general principles, see [Prusa's print surface preparation](https://help.prusa3d.com/article/print-surface-preparation_686951) and [first-layer guidance](https://help.prusa3d.com/article/first-layer-issues_1804). These describe Prusa sheets, not the exact installed plate.

## Load or unload filament

The top-mounted [eSUN eBOX Lite](care-for-filament.md#load-a-spool-and-print) serves as the usual enclosed spool holder. Check its stability and make sure the spool rotates freely and the outlet-to-extruder path is clear before feeding filament.

1. With the printer idle, raise the nozzle clear of the bed using the movement controls after homing, if needed.
2. Preheat to the temperature appropriate to the actual filament and hotend. Do not force cold filament through the nozzle.
3. For loading, trim the filament end, guide it into the extruder, and feed it through the filament path. Use the extruder's release lever where applicable or the firmware's load/extrude function if available. Continue gently until material flows from the nozzle. Stop if the extruder clicks repeatedly, material does not feed, or the path is obstructed.
4. For unloading, heat for the installed material and use the unload function or release the extruder and gently withdraw the filament while hot. Secure the loose end to the spool.
5. Remove loose extruded material with suitable tools, keeping clear of hot and moving components. If not printing, turn off the heaters and allow the hotend to cool with cooling fans operating.

The exact feed path and available filament menus depend on the hardware. Do not disassemble the hotend or apply force to a blockage as part of ordinary loading.

## Use cleaning filament when needed

The supplied 100 g eSUN cleaning filament is for clearing residual material from the nozzle, not for making objects. Ordinary PLA-to-PLA color changes can usually be handled by purging with the next PLA. Save cleaning filament for persistent color residue, suspected partial contamination or material changes that warrant it.

1. With the printer idle and supervised, home and raise the nozzle clear of the bed. Heat to the normal extrusion temperature of the last PLA/PLA+ used, within the stock hotend's limits.
2. Unload the previous filament as described above. Feed the cleaning filament through the extruder and Bowden tube as you would ordinary filament. Follow the instructions on its package.
3. Gently purge until the extruded cleaning material looks clean. Stop if it does not flow normally; do not force a blocked nozzle or keep increasing temperature.
4. Unload the cleaning filament while hot as directed by its instructions, load your PLA and purge until the new PLA flows consistently. Turn off heating if not printing, and let the cooling fans run until the hotend cools.

[eSUN's cleaning filament guidance](https://www.esun3d.com/news/esun-formally-launches-its-online-cleaning-filament/) explains its purpose and material transitions. Its broad temperature compatibility does not raise this printer's safe hotend temperature. Do not attempt high-temperature cleaning or disassembly to fix a fully blocked nozzle; seek experienced help. Store the remaining cleaning filament dry and labeled.

## Print from the printer microSD card

1. Slice a small model for the actual printer as described in [Getting started](../tutorials/getting-started.md#prepare-for-a-first-print).
2. Save the resulting G-code to the printer's compatible FAT-formatted microSD card. Use a short, simple filename; safely eject the card from the computer. Do not use or format the Pi's system card.
3. With no other job running, insert the card in the printer's accessible print-file slot. Select the file from **Print**, check the name, and confirm. If the Pi is connected, make sure OctoPrint is idle and is not sending commands.
4. Stay at the printer while it homes, heats and begins the first layer. Look for smooth motion and adhesion without scraping or dragging filament. Use Pause only when intending to resume; use Stop/Cancel for a failed job. If unsafe heating or motion cannot be stopped with controls, use the physical power switch.
5. After completion, verify heating has stopped, allow the PEI plate and part to cool, and follow [PEI plate care](#care-for-the-magnetic-pei-plate) to remove the part without prying against the bed.

A successful print does not require the Raspberry Pi, a browser, or any plugin. For browser-based printing, see [Operate OctoPrint](operate-octoprint.md).

## Use the printer maintenance tools

Look for the original Ender 3 V2 toolkit supplied at handover before purchasing tools. Keep its hex keys, spanners and other tools together (check the actual contents). Use a correctly fitting tool to tighten a known loose fastener only when needed; do not routinely tighten everything, adjust bed knobs or disassemble the hotend. Switch off, unplug and cool the printer before mechanical work. Get experienced help if an adjustment affects safety or geometry.

- Keep a dedicated clean, lint-free cloth for the cooled PEI plate and a separate soft cloth for dust on the printer frame. Avoid transferring grease from moving parts to the bed. Use the [plate care instructions](#care-for-the-magnetic-pei-plate).
- A copper nozzle brush may be included. Use it only for loose external residue on the brass nozzle, never on the PEI coating. The conductive bristles can short heater or thermistor wiring. Do not brush an energized hotend or touch wiring, connectors, the heater cartridge, thermistor or probe. For loose residue, work with the printer cool, switched off and unplugged, and brush gently. If residue will not release safely, stop and seek experienced help rather than scraping aggressively or brushing around live wiring.
- Cloth gloves may also be included. Use clean gloves to handle the cooled plate by its edges if desired, or to grip cool parts of the frame when repositioning the printer. Ordinary cloth gloves are not heat-resistant protection. Never use them around moving parts, and do not lift the printer by the bed, gantry accessories or eBOX Lite. Remove or secure the dryer before moving the printer.

For internal nozzle residue, see [cleaning filament](#use-cleaning-filament-when-needed). For cutters, pliers and sanding finished objects, see [print cleanup](clean-up-prints.md).

## Use the spare parts when needed

You already have a nozzle cleaning pin, spare harder POM rollers, a PTFE tube cutter and two kinds of spare tubing. Keep them labeled and stored together. See the [supplied parts list](../reference/printer-firmware.md#tools-and-spare-parts-for-future-repairs). Leave working components in place.

### Nozzle cleaning pin

Try normal purging and [cleaning filament](#use-cleaning-filament-when-needed) first if extrusion is inconsistent. If a small obstruction remains at the nozzle opening, a correctly sized cleaning pin can help dislodge it. The nozzle must be hot enough to soften the existing filament. Keep the printer idle and supervised, with the nozzle safely above the bed; avoid hot surfaces, wear eye protection and handle the sharp pin carefully. Insert it gently from below, never forcing or bending it. If the blockage persists, stop and seek help rather than repeatedly increasing the temperature or dismantling a hotend.

### Y-axis rollers

The POM wheels support the bed carriage as it travels along the center rail. With the printer cool, off and unplugged, check for rocking, rough travel, flat spots or damaged wheels. Clean the wheels and rail first. A little dust alone does not establish that a roller needs replacement.

The supplied harder POM wheels are spares for future wear, not a required upgrade. If replacement is necessary, check their dimensions against the existing wheels. Ask for help with the carriage and eccentric adjustment if unfamiliar: the bed should move smoothly without wobble or excessive wheel pressure. Recheck nozzle height and bed alignment, then rebuild and save the mesh after any work that changes bed geometry.

### PTFE filament tubing

The original main Bowden tube is still installed. Keep the 2 m black PTFE tubing for a possible replacement and the 2 m regular tubing for compatible filament-guide applications, such as the eBOX Lite outlet. Do not replace an intact, freely feeding tube just because spares are available.

A kink, damaged end, loose fitting or recurring feeding problem may warrant inspecting the tube. The stock hotend uses a PTFE-lined filament path; an incorrectly seated tube can leave a gap where molten plastic collects. Before replacing the main tube, confirm compatible dimensions, fittings and temperature rating. Use the supplied cutter to make a square, clean end, match a suitable length to the original routing, and ensure the hotend end seats correctly against the nozzle according to the model-specific procedure. Check that the tube cannot pull out or restrict full axis travel. Black coloring alone does not establish heat resistance or permit higher printing temperatures.

For these repairs, see the [Ender 3 V2 manual's maintenance section](https://www.manualslib.com/manual/1869756/Creality-Ender-3-V2.html?page=32), including nozzle cleaning, roller assemblies and Bowden tube replacement. Get experienced help for hotend disassembly or uncertain fit. After mechanical work, inspect the printer, check normal movement and extrusion, and perform a small supervised test print.

## Check the X- and Y-axis belts

The belts move the printhead and bed. If a print develops shifted layers, or a belt looks slack, check the belts before changing slicer or firmware settings. These symptoms can have other causes.

![X-axis printhead belt with its blue tensioner at the right end of the gantry, and Y-axis bed belt with its blue tensioner at the front of the center rail.](../images/axis-belt-tensioners.svg)

- **X axis:** the printhead travels left and right along the horizontal rail. Its blue tensioner is at the right end.
- **Y axis:** the bed travels forward and backward. Its blue tensioner is at the front end of the center rail, below the bed.
- The large black knobs beneath the bed adjust bed alignment, not belt tension.

With the printer cool, switched off and unplugged, look for obvious slack, fraying, missing teeth or obstructions. A belt should be reasonably taut, not stretched tight. If movement is normal and the belts look sound, leave the knobs alone.

If a belt is clearly loose, turn only that axis's tensioner a small amount clockwise to increase tension (counterclockwise to reduce it). Check again after each small adjustment. Stop if the belt becomes excessively tight, the knob resists or movement binds. Do not lubricate the belts or force the axes. Seek help for damaged belts or persistent problems.

Afterward, clear the bed and cable paths, power on, watch normal homing and make a small supervised test print. See the [Ender 3 V2 assembly guide, section 2.6](https://docs.sainsmart.com/article/fkyuwu4jhq-ender-3-v2-3-d-printer) and [Creality's belt tension guidance](https://www.creality.com/blog/3d-printer-belt-tension) for more detail. No fixed numerical tension target has been established for this printer.

## Save settings and maintain the baseline

Store only deliberate changes that you have verified. Keep a record of changed settings; do not reset to defaults to troubleshoot an unrelated problem. UBL meshes have their own save/load operations. Temperature autotuning and motion tuning are separate maintenance activities, not first-print prerequisites. Keep the installed printer firmware unchanged. Do not flash a newer build or reset the printer to defaults; a reliable rollback has not been established. See the [firmware reference](../reference/printer-firmware.md) for the limits of recovery.
