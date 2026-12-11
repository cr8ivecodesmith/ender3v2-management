# 6. Print from your browser with OctoPrint

Now that you can print directly, you can skip transferring the microSD card each time. The optional Raspberry Pi Zero 2 W is the small computer inside the honeycomb enclosure next to the printer's screen. It runs OctoPrint and sends G-code to the printer over USB. You still slice in PrusaSlicer and prepare the bed and filament as before.

## Connect to the print server

The USB cable connects the Pi to the printer's front USB port. You do not need to open the Pi's enclosure during normal use. The camera has a separate printed mount and ribbon cable; it was shown detached in the supplied setup photo. If you want to use the camera, secure it and route its ribbon clear of the moving bed and Y-axis rail before printing. Switch off and disconnect Pi power before handling a camera ribbon connector. Camera preview is optional and is not required to print.

![The Raspberry Pi is housed inside the honeycomb enclosure on the front-right side; the printer's USB port and print-file microSD slot are on the front-left side.](../images/front-connections.svg)

OctoPrint is already installed on the Pi. You don't need to install or update anything to use it. Its system card is separate from the printer's print-file card.

Keep this older software on your trusted home network only, never expose it to the internet, and dismiss update prompts. If you ever need to replace it, [keep a backup and use a separate Pi card](../how-to/operate-octoprint.md#before-maintenance-or-an-upgrade) with experienced help. Direct microSD printing is always an alternative.

1. If the Pi needs to join a new household Wi-Fi network, follow [Change Wi-Fi](../how-to/change-wifi.md). This is a one-time network task, not part of every print. Keep the original system card intact except for deliberate, backed-up changes.
2. With the Pi powered on, open `http://octopi.local/` in a browser on the same local network. If it doesn't open, find its current address in your router's client list or use the [network recovery guide](../how-to/recover-print-server-network.md). You can still print directly while resolving network problems.
3. Sign in using the handover account. Review account access and replace old credentials privately; never paste passwords or API keys into a chatbot.
4. Power on the idle printer, confirm the USB data cable is connected, and use OctoPrint's **Connection** controls. Keep the existing connection settings if they work. Confirm the state is **Operational** and temperatures look plausible.

## Print

1. Prepare the printer exactly as for a [direct print](make-your-first-print.md#before-you-start), with no other job running.
2. In **Files**, upload your own sliced G-code. Select it, check the filename and choose **Print**.
3. Stay physically present through heating, homing and printing, especially the first layer. Use **Cancel** if the print is failing; a camera is optional and not a substitute for supervision.
4. Keep the Pi powered and the USB cable connected during the job. Closing the browser does not stop an ongoing streamed print. Do not start another job from the printer's screen.
5. When finished, verify heating is off, allow the PEI plate to cool and [remove the part gently](../how-to/operate-printer.md#care-for-the-magnetic-pei-plate). Shut the Pi down properly while idle before disconnecting power.

The **State**, **Files**, **Temperature** and **Control** areas are enough to begin. Explore plugins, camera, backups and other administration only as needed in the [OctoPrint operation guide](../how-to/operate-octoprint.md).

With the [AI context prompt](../getting-help.md), add: "Help me access the already-installed OctoPi 0.18.0 / OctoPrint 1.10.3 from my local network. Ask whether the web page opens and whether the printer connects. Start with non-destructive checks; don't recommend reimaging or exposing ports."

## Next step

[**7. Solve problems and keep learning →**](keep-learning.md)

[Back to the learning guide](../../README.md#start-here)
