# Operate OctoPrint on the Ender 3 V2

OctoPrint 1.10.3 provides a browser interface to the printer through the Raspberry Pi's USB connection. See the [print server reference](../reference/print-server.md) for the installed versions and plugins. The [version-specific OctoPrint documentation](https://docs.octoprint.org/en/1.10.3/) is the best starting reference for settings and bundled plugins; newer tutorials may look different.

You can also [operate the printer directly](operate-printer.md) without OctoPrint. The legacy server should only be used on a trusted LAN, with no internet-facing access.

> **Do not accept routine update prompts.** Preserve the installed OctoPi, OctoPrint and plugin versions. They already provide the features described here. If a change is necessary, follow the [backup and migration guidance](#before-maintenance-or-an-upgrade) first.

For a guided first browser-based print, use [Print from your browser](../tutorials/print-with-octoprint.md) after completing a direct print. This page is the detailed operational guide.

## Open and explore the interface

On the same local network, open `http://octopi.local/` and sign in. If necessary, use the Pi's address from the router's DHCP lease list. See [change Wi-Fi](change-wifi.md) or [network recovery](../runbooks/recover-print-server-network.md) if access fails.

| Area | What to use it for |
| --- | --- |
| Connection | Connect/disconnect the printer over USB; check the serial connection. |
| State | Job status, elapsed time, estimated remaining time and print controls. Estimates are approximate. |
| Files | Upload, select, organize and start prepared G-code files. |
| Temperature | View current/target nozzle and bed temperatures, their history, and set targets when appropriate. |
| Control | Home, jog, extrude and operate supported manual controls; may include a live camera view. Only use with physical supervision. |
| GCode Viewer | Inspect the toolpath and printing progress; does not prove the physical result. |
| Terminal | View serial communication and send commands when diagnosing a known issue. Avoid executing unfamiliar G-code. |
| Timelapse | Configure or review recordings if the camera is connected and configured. |
| Settings (wrench) | Printer profile, connection options, access control, plugins and maintenance settings. |
| System menu | Server actions such as shutdown when configured and permitted. |

The printer must be powered on and connected over USB for printer controls. A functioning web interface alone does not prove a functioning serial connection.

## Print a file

1. Complete the [getting-started checks](../tutorials/getting-started.md#prepare-for-a-first-print), load the correct material, clear the plate, and ensure the printer is idle.
2. Power on the printer and Pi. Confirm the USB data cable is connected. In **Connection**, connect if necessary; use existing working port/baud settings or automatic detection if appropriate. Check that the state reads **Operational** and that idle temperatures look plausible.
3. Slice for the actual printer, including its UBL-compatible start G-code and correct material. In **Files**, upload the exported G-code, select it, verify the name, and choose Print. There is no need to transfer it onto the printer's microSD card for a normal USB-streamed job.
4. Stay physically present while the printer homes and begins printing. Monitor the first layer and temperatures. Use Pause only for a temporary interruption, or Cancel to abandon the job. If unsafe movement or heating cannot be stopped with controls, switch the printer off physically. The camera does not replace supervision.
5. Keep the Pi running and the USB connection intact throughout a USB-streamed job. Closing the browser does not stop OctoPrint's ongoing job; turning off the Pi can interrupt it. Do not start another print from the printer display.
6. Confirm completion and that heater targets are off. Allow the PEI plate to cool and follow [PEI plate care](operate-printer.md#care-for-the-magnetic-pei-plate) to remove the part. If shutting down the Pi, use its configured shutdown action while idle, or `sudo poweroff` on the Pi, then wait for shutdown before disconnecting power.

## Understand the installed plugins

The [inventory](../reference/print-server.md#octoprint-plugins) records exact installed versions. You do not need to reinstall or enable additional plugins for a basic print.

| Plugin | When to use it |
| --- | --- |
| Bed Visualizer | View a plot of the measured bed mesh to understand surface variation. Check its configured G-code is appropriate for UBL before asking it to probe; probing moves the printer. A plot is not proof that compensation is active. |
| Slicer Thumbnails | Recognize files by preview images when the slicer includes a compatible thumbnail format. |
| M73 Progress | Send progress estimates to compatible firmware for display; may work in the background. |
| Resource Monitor | Check Pi CPU, memory or other resource usage when the interface is slow. |
| Arc-Welder | Optional conversion of compatible G-code segments into arc moves; confirm firmware arc support first. Leave conversion off for an initial troubleshooting baseline if not known to work. |
| Creality-2x-temperature-reporting-fix | Background compatibility workaround for certain Creality firmware temperature reports. Its necessity with the installed MRiscoC build is not established. |
| Marlin EEPROM Editor | Inspect supported firmware parameters. Editing or storing values is advanced maintenance, not part of normal printing. |
| Firmware Updater | Leave unused. Firmware flashing is not part of normal operation; its presence does not establish that the installed controller can be safely flashed or restored. |

These capabilities are described from installed plugin metadata and upstream descriptions, not individual physical tests. Use **Settings → Plugin Manager** to inspect current versions and find plugin project links. The [official plugin directory](https://plugins.octoprint.org/) and [1.10.3 bundled plugin documentation](https://docs.octoprint.org/en/1.10.3/bundledplugins/index.html) explain additional features. Current plugin releases may not work with the old Python/OctoPrint environment.

## Bed leveling and camera

Use the direct [bed preparation procedure](operate-printer.md#prepare-the-bed-and-nozzle) for first-time calibration. OctoPrint can communicate with the printer and Bed Visualizer can plot compatible mesh output, but it does not replace the printer's UBL configuration. Avoid running arbitrary leveling macros from another firmware.

If a camera is attached, check the live view in Control. Timelapse depends on working camera snapshots and sufficient Pi storage. Camera preview and timelapse have not been verified for this baseline. Keep camera access private; the camera stream may have different access controls from OctoPrint itself.

## Before maintenance or an upgrade

Keep the supplied versions as a snapshot in time. Dismiss ordinary update notifications for OctoPrint, installed plugins and the Pi operating system. Do not use Firmware Updater to flash the printer. Network configuration and account management are normal owner tasks, not software upgrades.

### Preserve a fallback

Even if no upgrade is planned, arrange a complete backup of the Pi's system microSD card when practical. This is different from the printer's card for G-code.

1. In OctoPrint, **Settings → Backup & Restore** can create an application backup. Download it and store it privately; it is useful for settings but is not a full system image.
2. When the printer is idle, shut down the Pi cleanly. Wait for shutdown, disconnect power and remove the Pi's card.
3. On a computer with a card reader, use a trusted disk-imaging tool to **read** the entire card (all partitions) into an image file. Check the selected source device carefully. Do not format, erase or write to the original card. Keep the image and original card private because they may contain account credentials and Wi-Fi details.
4. Verify the image and, if possible, restore it to a separate compatible card of sufficient capacity and check that it boots, the web interface opens and the printer connection works. Never claim that a backup is restorable merely because an image file exists. Ask an experienced person for help if unfamiliar with disk imaging.

### If a new server installation becomes necessary

The old software is no longer a supported security baseline. Use it only on a trusted local network, with no internet-facing access. If it becomes unsafe or incompatible, disconnect the Pi and use direct microSD printing. Do not accept a routine update notification to try to fix it.

If you need browser-based printing again, get experienced help to install a supported OctoPi image on a **different** microSD card. Retain the untouched original card as the simplest fallback. Check plugin compatibility, restore only appropriate settings, verify connectivity and perform a supervised test print before relying on the replacement. To return to the original setup, shut down the Pi, disconnect power and swap the original card back in, provided it remains suitable for safe local use.

The Pi backup does not preserve the printer controller firmware or its settings. See the [firmware reference](../reference/printer-firmware.md) for why firmware updates should be avoided.

See [OctoPrint's 1.10.3 release notes](https://octoprint.org/blog/2024/11/05/new-release-1.10.3/) for the release-specific context and the [print server reference](../reference/print-server.md#version-specific-resources-and-support) for the legacy software limitations.
