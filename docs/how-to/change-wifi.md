# Connect the print server to a new Wi-Fi network

Use this procedure to connect the [OctoPi 0.18.0 print server](../reference/print-server.md) to another Wi-Fi network, such as when moving it to another household or changing routers. Newer Raspberry Pi OS or OctoPi installations may use a different configuration mechanism.

See the [verification status](../reference/print-server.md#verification-status) for the scope of validation of this procedure.

## Before you start

- Have a microSD reader, a plain-text editor, and the new network name (SSID) and password. Enter credentials locally; do not paste them into chat or a shell command.
- Use a trusted 2.4 GHz network with WPA2-Personal and a router that provides DHCP (automatic network settings). The Zero 2 W cannot join a 5 GHz-only network. Avoid WPA3-only, captive-portal, or guest networks that isolate wireless clients.
- With the printer idle, shut down the Pi from OctoPrint's system menu or run `sudo poweroff` **on the Pi** if you have shell access. Wait for shutdown before disconnecting Pi power or removing the card. If you cannot reach the Pi, try the local console in the [recovery runbook](../runbooks/recover-print-server-network.md).

## Back up and edit the profile

1. Insert the microSD card in your computer. Open the small `boot` volume containing `octopi-wpa-supplicant.txt`. If the computer offers to format another partition, decline. On Linux, run `lsblk -o NAME,PATH,SIZE,TRAN,RM,FSTYPE,LABEL,MOUNTPOINTS` to confirm the partition belongs to the removable card; device names can change.
2. Make a backup first. On Linux, run the following **on the computer with the card reader**, replacing `/path/to/mounted/boot` with the mount point from `lsblk`. Use a private, preferably encrypted home directory that is outside any repository or synced folder. Keep the printed backup path for rollback. Continue only if the copy succeeds.

   ```sh
   BOOT='/path/to/mounted/boot'
   BACKUP=$(mktemp -d "$HOME/octopi-wifi-backup.XXXXXXXX") &&
     install -m 600 -- "$BOOT/octopi-wpa-supplicant.txt" "$BACKUP/octopi-wpa-supplicant.txt" &&
     printf 'Private backup: %s\n' "$BACKUP"
   ```

3. Open `octopi-wpa-supplicant.txt` on `boot` in the editor. In the single uncommented `network` block, replace the text inside the quotes on the `ssid` and `psk` lines. Match case exactly and keep straight quotes. If the network name or password itself contains a double quote or backslash, consult the [OctoPrint Wi-Fi FAQ](https://faq.octoprint.org/wifi-setup) before editing. Leave the global `ctrl_interface` and `update_config` settings intact. Change the active `country=` line only if the installation is moving to a different country; use the new country's two-letter code.

   ```text
   network={
     ssid="YOUR_WIFI_NAME"
     psk="YOUR_WIFI_PASSWORD"
   }
   ```

4. Save as plain text with Unix (LF) line endings. Reopen **the file on the card** and check for one uncommented network block, matching braces, straight quotes, and the intended credentials. Don't share the file or screenshots of it. The Wi-Fi password is stored on the card, so protect access to the card and its backup.
5. Close the editor and eject the card in the file manager. On Linux, if ejecting manually, unmount **each mounted partition** with `udisksctl unmount -b /dev/DEVICE_PARTITION`, substituting verified device paths. Check `lsblk` again: neither card partition should have a mount point. If a volume is busy, close any files and terminals using it, then retry before removing the card.

## Verify connectivity

1. Reinsert the card with Pi power disconnected, then power the Pi. Allow a few minutes for boot and Wi-Fi association.
2. On a computer or phone on the same LAN, open `http://octopi.local/`. In the router's client or DHCP lease list, confirm the Pi has a current lease. If the name does not work, open `http://<Pi-address>/` using the address from that list.
3. Sign into OctoPrint to verify application access. If a camera is connected, check its live preview separately. No heating, movement, or print is needed to verify network access.
4. If you cannot connect or need to restore the old profile, follow the [recovery runbook](../runbooks/recover-print-server-network.md).
