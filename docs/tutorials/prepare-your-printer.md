# 3. Get the printer ready

This is a hands-on preparation for the first print, especially after moving the machine. Use its screen and rotary knob: turn to highlight a choice, press to select.

## Meet the printer

![Illustration of the Ender 3 V2 with its top-mounted eBOX Lite, filament guide, extruder, Bowden tube, hotend, probe, PEI plate, spacers, control screen and Raspberry Pi enclosure.](../images/ender3v2-overview.svg)

| Part | What it does |
| --- | --- |
| eSUN eBOX Lite | The enclosed spool holder on top of the printer also warms and dries filament. |
| Extruder | Pulls filament from the box and pushes it through the Bowden tube. |
| Bowden tube | The original tube guides filament from the extruder to the hotend. |
| Hotend and nozzle | The original hotend melts plastic; the 0.4 mm brass nozzle deposits it. |
| Creality magnetic PEI plate | A removable print surface that helps PLA stick and makes removing cooled prints easier. |
| Silicone bed spacers | Replace the original springs and help keep bed alignment stable. |
| Automatic leveling probe | Measures the bed so the printer can compensate for small height differences. |
| X and Y belts | Move the printhead left/right and the bed forward/backward. The blue tensioner knobs are for [occasional belt maintenance](../how-to/operate-printer.md#check-the-x--and-y-axis-belts). |
| Screen and knob | Let you prepare, move and control the printer. |
| Raspberry Pi (optional) | Runs OctoPrint from inside the honeycomb enclosure next to the screen. |

The printer's software (firmware) is MRiscoC Professional Firmware 2.1.3, May 2023, with probe-assisted Unified Bed Leveling (UBL). Generic Ender videos can show different menus. If a menu looks different, check the linked firmware guide or ask for help before choosing an unfamiliar option.

## Before powering on

- Place the printer on a stable, level, nonflammable surface with ventilation and room for the moving bed and spool.
- With power disconnected, check for shipping damage, loose cables, obstructions and obvious loose mechanical parts. Check the power supply voltage selector against local mains. If unsure, get experienced help before powering on.
- Keep children, pets, loose clothing and fingers away from moving or hot parts. Do not leave heating or printing unattended.

Use the supplied automatic voltage regulator (AVR) for printer power. Confirm that its output voltage matches the printer's voltage selector and that its continuous power rating is sufficient for the printer; use a suitable grounded outlet. See [power setup](../how-to/operate-printer.md#connect-the-voltage-regulator). The AVR does not provide battery backup.

## Load PLA

PLA and PLA+ are good starting materials for this Bowden machine. PLA is generally easy to print but can soften in a hot environment and deform under sustained load. Save flexible or higher-temperature materials for later exploration. The eSUN eBOX Lite on top of the printer is your usual spool holder. It can also warm PLA/PLA+ using heating level 1 when needed. You can print directly from it with heating off if the filament is already dry. Keep the other spools in the supplied vacuum bags using the USB vacuum pump. If you will not print for a while, bag the active spool too. See [filament care](../how-to/care-for-filament.md) for drying and [storage](../how-to/care-for-filament.md#store-between-prints).

1. Check that the dryer is securely supported on top of the printer, its cord is clear of moving parts and its vents are unobstructed. Place the spool inside, thread the filament through the outlet toward the extruder and close the lid. Check that the spool turns freely. Power on the printer.
2. Use **Prepare → Auto Home** if needed to establish the printer position; watch the probe and movement. Raise the nozzle clear of the bed using the movement controls.
3. Choose the preheat option in **Prepare** (or set the appropriate temperature for your spool). Wait until the nozzle is hot enough for loading. Preheating means bringing the machine to temperature.
4. Trim the filament end. Press the extruder release lever and gently feed the filament through the extruder and Bowden tube toward the nozzle. Alternatively use the firmware's load/extrude option if present.
5. Continue gently until plastic flows from the nozzle. This is priming. Remove loose plastic with a suitable tool without touching hot parts. If the extruder clicks repeatedly or plastic does not come out, stop rather than forcing the filament.

When pausing preparation, switch off the heaters and allow the hotend to cool with the fans operating. See [filament handling](../how-to/operate-printer.md#load-or-unload-filament) for unloading.

## Run automatic bed leveling

![Close-up illustration of the leveling probe, nozzle, magnetic PEI sheet, heated bed, silicone spacer and adjustment knob.](../images/bed-and-probe.svg)

Your printer already has silicone spacers to help keep the bed aligned. Leave the bed adjustment knobs alone unless there is a problem. For your first print, make and save a fresh bed mesh (a map of small height differences).

1. With the printer cool, check that the magnetic PEI plate is clean and seated flat, with no debris underneath. If the bed is loose, visibly tilted or damaged, stop and get help rather than probing or printing.
2. Preheat the bed to the temperature you will use for printing (60 °C for the supplied PLA+ preset). Keep clear of hot and moving parts.
3. Use **Prepare → Auto Home** and watch the probe. Stop if the probe fails to deploy, movement is abnormal or the nozzle approaches the bed without stopping.
4. Find the mesh leveling menu and select memory slot **0**. Run the automatic mesh-building option (often **Auto build Mesh**) and watch it measure the bed.
5. If the measurements complete normally, choose **Save Mesh** for slot 0 and verify that the mesh can be loaded again. If readings are missing or show unexpectedly large height differences, stop and use the [bed maintenance guide](../how-to/operate-printer.md#maintain-bed-alignment-and-nozzle-height).

Check that the nozzle height (Z-offset) is still appropriate before printing, using the [nozzle-height check](../how-to/operate-printer.md#check-nozzle-height) if needed. Leave the existing setting unchanged if it is correct; do not copy a historical value. If you are unsure whether the nozzle has safe clearance, get experienced help before starting.

The supplied slicer profile loads and activates your saved slot-0 mesh automatically at the start of the print. This helps the first layer follow the bed surface. You do not need to rebuild the mesh for every print.

For menu illustrations, see [MRiscoC's Mesh Leveling Menu](https://github.com/mriscoc/Ender3V2S1/wiki/Mesh-Leveling-Menu). Menus may differ on the installed May 2023 firmware. If you cannot find a control, ask for help before proceeding.

## Check your result

You're ready for the next lesson when filament flows smoothly, the printer homes normally, the nozzle height is correct and your saved mesh can be loaded from slot 0. Before printing for the first time, complete the [one-time slicer and movement checks](../how-to/set-up-prusaslicer.md#before-you-print) with experienced help if needed. If anything looks unsafe, stop rather than trying a print.

For visual orientation, watch [CHEP's Ender 3 V2 setup](https://www.youtube.com/watch?v=X6cqQZTc-4Q). Its stock glass bed, springs and manual leveling may differ from your upgraded machine, as may its firmware menus. See [learning resources](../learning-resources.md) for more.

With the [AI context prompt](../getting-help.md), add: "Guide me through loading PLA and running automatic mesh leveling on this printer, one step at a time. Help me save and verify slot 0. Ask what I see on the screen. Don't tell me to adjust the bed knobs unless there is evidence that mechanical alignment needs attention. Use the MRiscoC guidance, not a generic stock firmware menu."

## Next step

[**4. Make your first print from microSD →**](make-your-first-print.md)

[Back to the learning guide](../../README.md#start-here)
