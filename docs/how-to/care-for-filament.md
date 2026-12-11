# Use the eSUN eBOX Lite and care for filament

Your eSUN eBOX Lite sits on top of the Ender 3 V2. It is both a dryer and an enclosed spool holder. You can leave the spool inside and feed the printer directly from the box, with or without heating.

## Load a spool and print

See the [printer illustration](../tutorials/prepare-your-printer.md#meet-the-printer) to recognize the top-mounted box and the filament path.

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

Keep filament as dry as practical, especially in humid conditions. The eBOX Lite is for the spool you are currently using. It reduces exposure to room air but is not airtight. The supplied reusable vacuum bags and USB vacuum pump are for storing your other spools. If you do not expect to print for a while, unload the active spool too and put it in a vacuum bag rather than leaving it in the box.

1. Unload the filament using the [printer controls](operate-printer.md#load-or-unload-filament) and secure the loose end in a spool hole or clip so it cannot tangle.
2. If necessary, dry the spool first and allow it to cool. Place it inside a vacuum bag, with suitable dry desiccant if available.
3. Close the bag's zipper seal completely. Keep the filament end and spool edges away from the seal and valve.
4. Place the USB vacuum pump against the bag's valve and operate it according to its instructions until the bag is snug around the spool. Stop if the bag or spool begins to deform; extreme compression is unnecessary.
5. Check that the valve is closed or capped as designed. Label the bag with the material and color if useful, and store it somewhere cool, dry and out of sunlight.

When you want another color or spool, open its bag, put the spool in the eBOX Lite and feed the printer as usual. Reuse the bag if its seal and valve are intact.

Check stored bags occasionally for leaks or loss of vacuum, and reseal or replace damaged bags. Vacuum packaging slows moisture exposure; it does not dry already-wet filament, and a tight bag is not proof of dryness. Silica gel (the moisture-absorbing beads, also called desiccant) gradually becomes saturated. Check the sachets or beads in the dryer and storage bags when changing spools and before storing them for a longer period. Replace saturated sachets, or regenerate reusable silica gel according to its manufacturer's instructions. If it is indicating silica gel, use the product's own color-change chart; ordinary non-indicating beads do not visibly change color. Keep desiccant contained and away from the filament path, heater, children and pets. The exact bag and pump models are not recorded; use their own instructions for valve operation, power and duty cycle.

## Need help?

Use the [AI context prompt](../getting-help.md) and add: "I have an eSUN eBOX Lite mounted above my Ender 3 V2, feeding directly to the Bowden extruder. I'm using [filament brand/material]. My question is [describe the issue]. Refer to the eBOX Lite manual, help me identify the TEMP and TIME controls or check the filament feed path, and avoid assuming the displayed heating level is a temperature."

Return to [Get the printer ready](../tutorials/prepare-your-printer.md#load-pla) or [Solve problems and keep learning](../tutorials/keep-learning.md).
