# 7. Solve problems and keep learning

You now have two ways to print. You don't need to memorize all the causes of printing problems. Learn how to observe, investigate and make one change at a time.

## Start with what you see

If movement, heating or electrical behavior seems unsafe, stop and seek experienced help. For ordinary failed prints, record the symptom and when it occurred, let the printer cool as appropriate, then check the simplest likely causes first.

| Symptom | Where to start |
| --- | --- |
| First layer lifts or scrapes | Check that the PEI plate is clean and seated flat; check the nozzle gap and saved mesh with the [bed preparation guide](../how-to/operate-printer.md#prepare-the-bed-and-nozzle). |
| Popping sounds, bubbles, unusual stringing or rough extrusion | Moisture may be involved. Check the material and temperature, then consider [drying the filament](../how-to/care-for-filament.md#dry-a-spool). These symptoms can also have other causes. |
| Layers shift sideways or forward/backward | Check for obstructions and loose or damaged [axis belts](../how-to/operate-printer.md#check-the-x--and-y-axis-belts). Do not tighten belts that are already correctly tensioned. |
| Filament does not flow | Check that the spool turns freely in the eBOX Lite and the outlet is unobstructed; verify nozzle temperature and the loading path; use [filament handling](../how-to/operate-printer.md#load-or-unload-filament). Do not force a blockage. |
| File not visible | Confirm plain G-code, the correct printer-side card, and a short filename; see [direct printing](../how-to/operate-printer.md#print-from-the-printer-microsd-card). |
| Browser can't reach OctoPrint | Check the Pi and network; use [Wi-Fi setup](../how-to/change-wifi.md) or [network recovery](../how-to/recover-print-server-network.md). |
| Printer restarts or loses power during printing | Stop and check the power source, regulator rating and connections when safe. See [power setup](../how-to/operate-printer.md#connect-the-voltage-regulator). An AVR cannot keep a print running through a complete outage. |
| OctoPrint opens but cannot connect | Check printer power and USB data cable, then [OctoPrint controls](../how-to/operate-octoprint.md#open-and-explore-the-interface). |

Take a picture of the failed print or screen. Use [getting help](../getting-help.md) to search or ask a chatbot with your actual configuration. Avoid arbitrary calibration commands, changing many settings or flashing firmware just to see if it helps. Keep the installed firmware and OctoPrint versions; dismiss routine update prompts. If a necessary server migration arises, [back up the Pi card and use a separate card](../how-to/operate-octoprint.md#before-maintenance-or-an-upgrade) with experienced help.

## Keep the printer useful

Keep the original Ender toolkit accessible for occasional maintenance. A copper nozzle brush and cloth gloves may also be in the supplied kit; check before buying replacements. Keep dedicated clean cloths for the plate and printer. See [maintenance tools](../how-to/operate-printer.md#use-the-printer-maintenance-tools) and [print cleanup](../how-to/clean-up-prints.md) for appropriate uses.

You also have [spare rollers, PTFE tubing, a tube cutter and a nozzle cleaning pin](../how-to/operate-printer.md#use-the-spare-parts-when-needed). Keep them for repairs when needed; there is no reason to replace working parts.

The included 100 g eSUN cleaning filament is an optional maintenance supply. Use it for residual material or suspected partial contamination, not as a required step before each print. See [nozzle cleaning](../how-to/operate-printer.md#use-cleaning-filament-when-needed).

Keep the [PEI plate clean](../how-to/operate-printer.md#care-for-the-magnetic-pei-plate) and [filament dry](../how-to/care-for-filament.md). Keep inactive spools in the supplied [vacuum bags](../how-to/care-for-filament.md#store-between-prints); the eBOX Lite holds the spool you are using. The silicone spacers help maintain alignment; use [bed maintenance and tramming](../how-to/operate-printer.md#maintain-bed-alignment-and-nozzle-height) only when a check indicates a need. Periodically inspect cables, [X- and Y-axis belts](../how-to/operate-printer.md#check-the-x--and-y-axis-belts) and the filament path while the machine is cool and powered off; don't adjust parts without a reason. Keep the original slicer bundle and record changes that work. Recheck the bed after transport or mechanical changes. For server backups and maintenance, see [OctoPrint operation](../how-to/operate-octoprint.md#before-maintenance-or-an-upgrade).

## When you won't be printing for a while

The Ender 3 V2 is an open-frame printer, so dust can accumulate on its bed and moving parts. Before leaving it unused for an extended period:

1. Finish or cancel any active print and unload the filament while the nozzle is at the appropriate unloading temperature.
2. [Vacuum-seal the cooled spool](../how-to/care-for-filament.md#store-between-prints), including the one in the eBOX Lite. Check the silica gel in the dryer and bags; replace saturated desiccant or regenerate it according to its instructions.
3. Turn off all heaters and allow the printer and dryer to cool completely. If using OctoPrint, shut down the Raspberry Pi properly before cutting its power. Switch off the equipment and disconnect mains power when putting it away.
4. Wipe away loose dust with a soft dry cloth and clean the PEI plate as needed. Cover the cool, unpowered printer with a clean dust cover. Do not cover the printer or dryer during operation or while still hot.
5. When returning to printing, remove the cover completely, inspect the printer and cables, check the clean plate and filament condition, then resume normal preparation.

## Make something of your own

Try measuring a simple object and designing an organizer or label with [Tinkercad](https://www.tinkercad.com/). Export an STL and use the same slicing and printing workflow. Explore tolerances by making small test pieces before committing to a long print.

Later, investigate other filaments through [material guides](https://help.prusa3d.com/materials). This printer is set up primarily as a PLA/PLA+ learning machine; other materials may require different temperatures, ventilation, hardware or handling. Flexible filament can be harder to feed through a Bowden tube. Don't assume that a material supported by another printer is suitable here.

Browse [learning resources](../learning-resources.md) for more ideas, explanations and demonstrations.

## What to do next

[**Find another model and keep making things →**](getting-started.md)

Revisit any tutorial as needed, or explore the [learning resources](../learning-resources.md) when you are ready to go further.

[Back to the learning guide](../../README.md#start-here)
