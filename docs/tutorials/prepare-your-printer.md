# 3. Get the printer ready

This is a hands-on preparation for the first print, especially after moving the machine. Use its screen and rotary knob: turn to highlight a choice, press to select.

## Meet the printer

| Part | What it does |
| --- | --- |
| Spool and extruder | Supply and push filament. |
| Bowden tube | The original tube guides filament from the extruder to the hotend. |
| Hotend and nozzle | The original hotend melts plastic; the 0.4 mm brass nozzle deposits it. |
| Magnetic PEI plate | A removable print surface that helps PLA stick and makes removing cooled prints easier. |
| Silicone bed spacers | Replace the original springs and help keep bed alignment stable. |
| Automatic leveling probe | Measures the bed so the printer can compensate for small height differences. |
| Screen and knob | Let you prepare, move and control the printer. |

The printer's software (firmware) is MRiscoC Professional Firmware 2.1.3, May 2023, with probe-assisted Unified Bed Leveling (UBL). Generic Ender videos can show different menus. Treat menu names here as navigation cues, not an exact tested transcript.

## Before powering on

- Place the printer on a stable, level, nonflammable surface with ventilation and room for the moving bed and spool.
- With power disconnected, check for shipping damage, loose cables, obstructions and obvious loose mechanical parts. Check the power supply voltage selector against local mains. If unsure, get experienced help before powering on.
- Keep children, pets, loose clothing and fingers away from moving or hot parts. Do not leave heating or printing unattended.

## Load PLA

PLA and PLA+ are good starting materials for this Bowden machine. PLA is generally easy to print but can soften in a hot environment and deform under sustained load. Save flexible or higher-temperature materials for later exploration. Store unused filament dry in a sealed bag with desiccant, and secure the loose end to the spool.

1. Power on and place the spool so filament can unwind freely.
2. Use **Prepare → Auto Home** if needed to establish the printer position; watch the probe and movement. Raise the nozzle clear of the bed using the movement controls.
3. Choose the preheat option in **Prepare** (or set the appropriate temperature for your spool). Wait until the nozzle is hot enough for loading. Preheating means bringing the machine to temperature.
4. Trim the filament end. Press the extruder release lever and gently feed the filament through the extruder and Bowden tube toward the nozzle. Alternatively use the firmware's load/extrude option if present.
5. Continue gently until plastic flows from the nozzle. This is priming. Remove loose plastic with a suitable tool without touching hot parts. If the extruder clicks repeatedly or plastic does not come out, stop rather than forcing the filament.

When pausing preparation, switch off the heaters and allow the hotend to cool with the fans operating. See [filament handling](../how-to/operate-printer.md#load-or-unload-filament) for unloading.

## Prepare the bed after transport

Your silicone spacers help the bed stay aligned, and the probe handles small height differences. You shouldn't have to adjust the knobs or rebuild the mesh for every print. After moving the printer, however, check the alignment and nozzle height once.

With the printer cool, make sure the magnetic PEI plate is seated flat and clean, with no debris underneath. Avoid touching the print surface. See [PEI plate care](../how-to/operate-printer.md#care-for-the-magnetic-pei-plate) if it needs cleaning. Then calibrate at the intended bed temperature.

1. Home the printer with **Prepare → Auto Home**. Stop if the probe fails to deploy or the nozzle approaches the bed without stopping.
2. Find **Bed Tramming** / the assisted tramming wizard. Follow its corner readings and turn the corresponding bed knobs only while the machine is stationary. This makes the bed roughly parallel to nozzle travel.
3. Use the **Z Probe Wizard** / Z-offset procedure to establish the nozzle's correct starting gap. Do not copy a historical offset or drive the nozzle into the surface.
4. Find the mesh leveling menu, select memory slot **0**, and run automatic mesh building (often **Auto build Mesh**). Observe the probe. Inspect the mesh for missing or unexpected readings and save the valid mesh in slot 0. Store deliberate settings as appropriate and verify the saved mesh can be loaded.
5. Follow the [detailed calibration procedure](../how-to/operate-printer.md#prepare-the-bed-and-nozzle) and [MRiscoC calibration guide](https://github.com/mriscoc/Ender3V2S1/wiki/Calibration-Guides) for screen illustrations and guidance. Menus differ by version; if you cannot identify a control, stop and seek help.

A mesh is a map of small bed-height differences. The supplied slicer profile loads and activates slot 0 after homing, rather than probing on every print. Recheck calibration after moving the printer, changing the nozzle or build surface, or when the first layer indicates a problem.

## Check your result

The machine homes without abnormal motion, filament flows, and the bed has a valid saved mesh and checked nozzle height. Complete the [one-time profile checks](../how-to/set-up-prusaslicer.md#before-you-print) before starting a job. If unsure, ask an experienced operator to help verify the physical setup. Never test a suspected unsafe configuration by printing.

For visual orientation, watch [CHEP's Ender 3 V2 setup](https://www.youtube.com/watch?v=X6cqQZTc-4Q). Its stock glass bed, springs and manual leveling may differ from your upgraded machine, as may its firmware menus. See [learning resources](../learning-resources.md) for more.

With the [AI context prompt](../getting-help.md), add: "Guide me through loading PLA and calibrating this printer after transport, one step at a time. Ask what I see on the screen. Use the MRiscoC guidance, not a generic stock firmware menu."

Next: [Make your first print](make-your-first-print.md).
