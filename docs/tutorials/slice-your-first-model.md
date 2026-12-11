# 2. Prepare your model in PrusaSlicer

A slicer turns the 3D model into layers and printer instructions. By the end of this tutorial, you'll have a G-code file for your Ender.

## Install and choose the presets

1. [Download PrusaSlicer](https://github.com/prusa3d/PrusaSlicer/releases/latest) for your computer. The supplied presets came from version 2.9.2. If a newer release changes the settings on import, use the [matching-version installation guide](../how-to/set-up-prusaslicer.md#install-prusaslicer) if supported by your OS.
2. Download the [preset bundle](../../profiles/prusaslicer/ender3v2-ubl-pla-plus.ini) using GitHub's **Download raw file** button. If you already have personal presets, back them up first.
3. Open PrusaSlicer. Choose **File → Import → Import Config Bundle** and select the downloaded INI file.
4. In the Plater, select these three presets in this order:

| Preset | Select |
| --- | --- |
| Printer (which machine?) | `Ender 3 V2 - MRiscoC UBL - 0.4 mm` |
| Print Settings (how to print?) | `Ender 3 V2 - 0.20 mm Normal` |
| Filament (which plastic?) | `Ender 3 V2 - eSUN PLA+` |

Check your spool label. The filament preset is for eSUN PLA+, not every PLA. Its nozzle temperatures are 215 °C for the first layer and 205 °C afterward, with a 60 °C bed. If your filament needs different settings, save a separate filament preset. Keep the original.

## Slice a small model

1. Return to the Plater and drag in the STL you downloaded. For a 3MF project, import its geometry without replacing your settings.
2. Place the model flat on the virtual bed; make sure it fits and that the three presets are still selected. Choose a model that needs no supports for now.
3. Select **Slice now**. Look through the layer preview using the slider. Check that the bottom starts on the bed and that the object looks complete, with no obvious unsupported sections.
4. Look at the estimated time and filament use. Export plain **G-code** (`.gcode`, not `.bgcode`) and save it on your computer using a short, simple filename.

You now have a file the printer can read. Don't run it just yet.

## One-time checks before the first print

The supplied profile is a portable copy of a previous configuration, not a newly tested print. Confirm the installed nozzle size, usable bed area, purge and end movement clearance, motion limits and mesh-loading instructions using the [technical profile checks](../how-to/set-up-prusaslicer.md#before-you-print). The startup script expects a valid mesh saved in slot 0; the next tutorial shows how to prepare it.

If you're uncertain about any of these checks, get help from an experienced operator before starting. Do not assume the preset is safe on unverified hardware or enlarge the bed size. You do not need to recreate the profile manually for each print.

## Need help?

[Prusa's first print with PrusaSlicer 2.9](https://help.prusa3d.com/article/first-print-with-prusaslicer-2-9_1753) illustrates the interface. Use its slicing concepts, not its Prusa-specific machine settings. [Printables integration](https://help.prusa3d.com/article/printables-in-prusaslicer_822448) is another way to find models.

With the [AI context prompt](../getting-help.md), add: "Walk me through importing the supplied bundle and slicing this model in PrusaSlicer. Ask for a screenshot of my selected presets and preview if needed. Explain any warning before I export."

## Next step

[**3. Get the printer ready →**](prepare-your-printer.md)

[Back to the learning guide](../../README.md#start-here)
