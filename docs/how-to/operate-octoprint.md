# Operate OctoPrint on the Ender 3 V2

Use this checklist for a normal USB print. See the [print server reference](../reference/print-server.md) for the server setup and [OctoPrint plugins](../reference/print-server.md#octoprint-plugins) for what is installed.

## Print a file

1. **Open OctoPrint.** On the same trusted local network, go to `http://octopi.local/` and sign in. If the name does not resolve, use the Pi's address from the router's DHCP lease list or follow the [network recovery runbook](../runbooks/recover-print-server-network.md).
2. **Prepare and connect.** Clear the build plate, check that the intended filament is loaded, and power on the printer. Confirm the USB cable is plugged in. If OctoPrint did not connect automatically, use **Connection → Connect**. Check that the printer state reads **Operational** and temperatures look plausible for an idle printer.
3. **Upload and print.** Slice for this Ender 3 V2, with the correct material and temperatures. In **Files**, upload the `.gcode` to OctoPrint, select it, verify the filename, and click **Print**. For a baseline or post-upgrade check, use the same small, known G-code file on both cards.
4. **Watch the print.** Stay with the printer and watch homing and the first layer. Use **Pause** for a temporary interruption you intend to resume, or **Cancel** to abandon the job. If motion or heating is unsafe and the controls do not respond, switch the printer off at its physical power switch. The camera is not currently verified and does not replace supervision.
5. **Finish or shut down.** Confirm OctoPrint is idle and the heaters have stopped heating. Let the printer cool before removing the part. If you also need to power off the Pi or remove its microSD card, use OctoPrint's **System → Shutdown system** while idle and wait for shutdown before cutting Pi power.

## Before maintenance or an upgrade

- Save the baseline `.gcode` separately. After a successful supervised print, create and download an archive from **Settings → Backup & Restore**. Keep it private and outside this repository.
- Refresh the [plugin inventory](../reference/print-server.md#octoprint-plugins) from **Settings → Plugin Manager**. Treat firmware and EEPROM tools as maintenance-only.
- Keep the original card intact when testing a new OctoPi image on a spare card. After restoring and reviewing the configuration, repeat the supervised print before relying on the new card.
