# 4. Make your first print from microSD

You do not need Wi-Fi, OctoPrint or a computer connected to the printer.

## Before you start

Complete [slicing](slice-your-first-model.md), [printer preparation](prepare-your-printer.md) and the [one-time profile checks](../how-to/set-up-prusaslicer.md#before-you-print). Use a small PLA model and stay at the printer. Never start a print if the nozzle, bed or movement clearance is uncertain.

## Print

![Illustration of the printer's front microSD slot and USB connection, with the Raspberry Pi enclosure and right-side screen shown for orientation.](../images/front-connections.svg)

1. With the printer idle, remove its print-file microSD card. This is **not** the system card inside the Raspberry Pi, which is housed in the honeycomb enclosure beside the screen. You don't need to open that enclosure to print from microSD.
2. Insert the print-file card in your computer or card reader. Copy your freshly sliced `.gcode` file to it, safely eject it and insert it back into the printer. If the card isn't recognized, see the [direct operation guide](../how-to/operate-printer.md#print-from-the-printer-microsd-card).
3. Clear the bed and check that the magnetic PEI plate is clean and seated flat. Confirm the spool can turn freely, the right filament is loaded, a valid mesh has been saved in slot 0 and no other print is running. Preheat/load if necessary; you don't need to rebuild the mesh for every job.
4. On the screen, select **Print**, choose your file and confirm. The supplied profile heats, homes, loads the saved bed mesh and primes the nozzle before printing the model.
5. Watch the first layer closely. Lines should adhere and join smoothly without being scraped off or dragged around. If the nozzle scrapes, material lifts, the probe fails or heating/motion is abnormal, stop the job. If the controls cannot stop unsafe heating or motion, switch the printer off physically.
6. After the print finishes, check that heater targets are off. Let the PEI plate cool to room temperature. Lift it off the magnetic base and gently flex it if it is designed to flex, so the print releases. Don't scrape the coating or force a stuck part. Return the clean plate to the bed, seated flat. Let the hotend cool with fans operating before shutting down.

For cleaning and stubborn prints, see [PEI plate care](../how-to/operate-printer.md#care-for-the-magnetic-pei-plate). If the print has a brim, support material or rough edges, see [clean up a finished print](../how-to/clean-up-prints.md).

## What you've learned

You have turned a model into a physical object without any print server. If it didn't work, note what happened rather than changing many settings. A good first layer and normal completion are the goal, not perfection.

Need help? Search for `PLA first layer adhesion 3D printing` or use the [AI context prompt](../getting-help.md) with a photo of the first layer and a description of what you saw.

## Next step

[**5. Experiment with print settings →**](experiment-with-print-settings.md)

Or repeat the process with another small model if you want more practice first.

[Back to the learning guide](../../README.md#start-here)
