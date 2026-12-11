# 1. Find something to make

You don't have to design your own model. People share designs for everyday objects, toys, tools and decorations online. Pick something small that you'd enjoy using.

## From an idea to an object

This printer melts a strand of plastic (filament) and builds the object one thin layer at a time. This is called FDM or FFF printing.

**Find a model → prepare it in PrusaSlicer → save the print file → print on the Ender 3 V2.**

You can send the print file to the printer in two ways:

- **Direct:** copy it to the printer's microSD card and use the screen and knob.
- **Network:** upload it in the OctoPrint web interface on the optional Raspberry Pi.

Start with the direct method. If Wi-Fi or the Pi stops working, the printer can still make things.

## Find a model

1. Open [Printables](https://www.printables.com/). Search for a cable clip, plant label, small tray or simple keychain.
2. Pick a small, single-piece model with a flat base that the designer says prints without supports (temporary structures that hold up overhanging parts).
3. Look at pictures of other people's prints and the designer's notes. Read the license before sharing, modifying or selling a design.
4. Download an STL file if available. A 3MF model is also usable, but may contain settings for another printer.

[Thingiverse](https://www.thingiverse.com/) and [MakerWorld](https://makerworld.com/) are good alternatives. On MakerWorld, download the model geometry rather than using a Bambu-specific print profile.

| File | What it means |
| --- | --- |
| STL | The shape of the object. |
| 3MF | The model, sometimes with multiple parts, colors or slicer settings. |
| G-code | Instructions telling a particular printer how to move, heat and extrude. |

**Always slice the model for your printer.** Do not run somebody else's downloaded G-code. If you open a 3MF project, import only its geometry or restore and check your own presets before slicing.

## Prepare for a first print

Before printing after transport, complete these tutorials in order. Do not skip the one-time hardware, calibration and profile checks:

1. [Prepare your model](slice-your-first-model.md).
2. [Get the printer ready](prepare-your-printer.md).
3. [Make your first print](make-your-first-print.md).

Use PLA or PLA+ to start. Stay with the printer for heating, movement and printing; a camera is not a substitute for supervision. The [handover references](../reference/printer-firmware.md#verification-status) describe what was and was not tested.

## Curious to learn more?

Watch [Thomas Sanladerer's 3D Printing Basics](https://toms3d.org/2020/06/12/3d-printing-basics/) or browse the [learning resources](../learning-resources.md). No need to watch everything first.

If you're unsure about a model, use the [optional AI context prompt](../getting-help.md) and add: "Here is the model link. Is it a suitable first PLA print on my Ender? Help me identify the downloadable model file, not a ready-to-print G-code file."

## Next step

[**2. Prepare your model in PrusaSlicer →**](slice-your-first-model.md)

[Back to the learning guide](../../README.md#start-here)
