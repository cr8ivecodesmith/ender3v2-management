# Use the eSUN eBOX Lite and care for filament

Your eSUN eBOX Lite sits on top of the Ender 3 V2. It is both a dryer and an enclosed spool holder. You can leave the spool inside and feed the printer directly from the box, with or without heating.

## Load a spool and print

1. Check that the existing top mount is secure, horizontal and stable with a loaded spool. Keep ventilation openings clear and the power cord away from moving parts. If the mounting is loose or damaged after transport, stop and use a stable separate surface until it is repaired.
2. With the box cool, open the lid. Put suitable dry desiccant in its designated rear compartment if available, and place the spool on the rollers.
3. Guide the filament through the outlet toward the Ender's extruder using the existing feed arrangement. Close the lid. Pull gently to check that the spool unwinds without catching and the filament does not rub or bend sharply.
4. Follow [Load PLA](../tutorials/prepare-your-printer.md#load-pla) to heat the printer nozzle and feed the filament through the extruder and original Bowden tube.

There is no need to transfer the spool to an open holder before printing. If the filament is dry, leave the heater off.

## Dry a spool

Moisture can cause popping at the nozzle, bubbles, excessive stringing or rough extrusion. These symptoms can also have other causes. Consider drying a spool that has been exposed to humid air for a long time or has an unknown storage history. Even a sealed new spool is not guaranteed dry.

The eBOX Lite uses **heating levels**, not a selectable temperature in degrees. Its manual recommends:

| Control | Setting for PLA/PLA+ |
| --- | --- |
| TEMP | Level 1 (roughly 40 °C air temperature under the manual's test conditions) |
| TIME | Remaining heating time in hours; adjustable in half-hour increments |
| TEMP level 0 | No heating |

1. Check the box, original power adapter, cord and mount before applying power. Use the supplied adapter or a manufacturer-approved equivalent.
2. Load the spool and close the cover. Turn on the dryer.
3. Use the mode button to reach **TEMP** and the up/down buttons to select level 1. If the display has gone dark, wake it with a button press first.
4. Switch to **TIME** and choose a heating duration suitable for the material and spool. For PLA, a supervised six-hour trial is a reasonable starting point if drying is needed; it is not an eBOX Lite manufacturer-specified drying duration or a guarantee of dryness. Reassess the result before repeating.
5. Let the timer count down. Keep the box closed during drying, do not touch the heating plate, and do not cover ventilation openings. You can feed filament during heating if the mounted setup is secure and you supervise it. Turn the dryer off when not in use.

See the [eBOX Lite user guide](https://manuals.plus/esun/ebox-lite-filament-storage-box-manual) for illustrations and controls. The measured air temperature varies with room conditions; the number on the TEMP display is a level, not degrees Celsius.

Given the relatively low air temperatures in the eBOX Lite manual, treat it as a convenient enclosure for maintaining filament condition and gentle drying, not a guarantee of recovery for severely moisture-saturated filament or high-temperature drying. See the [manufacturer's product page](https://www.esun3d.com/ebox-lite). Do not compensate by setting higher heating levels for PLA. General filament drying recommendations (for example, [Prusa's PLA recommendation](https://help.prusa3d.com/article/drying-filament_332086)) may specify temperatures higher than this unit delivers at level 1; they are not interchangeable eBOX Lite presets. Avoid household ovens.

## Store between prints

The closed box protects the loaded spool from dust and reduces exposure to room air, especially with dry desiccant, but it is not an airtight long-term storage container. Leave the spool in the box for convenient routine use; for longer storage, unload it and place the cooled spool in a sealed bag or container with dry desiccant. Secure the loose end to prevent tangles. Replace or regenerate desiccant according to its instructions.

## Need help?

Use the [AI context prompt](../getting-help.md) and add: "I have an eSUN eBOX Lite mounted above my Ender 3 V2, feeding directly to the Bowden extruder. I'm using [filament brand/material]. My question is [describe the issue]. Refer to the eBOX Lite manual, help me identify the TEMP and TIME controls or check the filament feed path, and avoid assuming the displayed heating level is a temperature."

Return to [Get the printer ready](../tutorials/prepare-your-printer.md#load-pla) or [Solve problems and keep learning](../tutorials/keep-learning.md).
