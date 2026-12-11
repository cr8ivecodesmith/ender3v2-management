# Recover an unreachable print server

If OctoPrint won't open, start with the network checks below. They help you work out whether the Pi has lost its Wi-Fi connection or its web interface is unavailable, without reinstalling anything. You can still print directly from the printer's microSD card while you troubleshoot.

These steps are for the [installed OctoPi 0.18.0 system](../reference/print-server.md); offline recovery has not been tested end to end.

## 1. Check power and the local network

- Check that the Pi has power and give it a few minutes to boot. Use a client on the same trusted LAN. A guest network may allow internet access while blocking access between devices.
- Open `http://octopi.local/`. If that fails, check the router's connected-device and DHCP lease lists for `octopi` and try `http://<Pi-address>/`. Look for a current lease and online status where shown; an old lease alone does not show that the Pi is connected now.
- **Address works, name fails:** Wi-Fi, addressing, and the web service work. Check that the client supports mDNS, that both devices are on the same LAN with multicast traffic allowed, and that there is no second `octopi`. Use the leased address while diagnosing discovery.
- **No current connection or lease:** Check that the intended 2.4 GHz network is available, that it accepts WPA2-Personal, and that DHCP is enabled. Check the Pi locally if possible, or inspect the saved Wi-Fi profile in step 3.
- **Current lease but neither web URL works:** Try the local console or, if you have the existing Pi login, connect with `ssh YOUR_PI_USER@PI_ADDRESS` from the client, replacing both placeholders. If SSH works, the network path is open; check the web services before changing Wi-Fi again.

## 2. Check status on the Pi

Run these commands **on the Pi** over SSH or at a local console (mini-HDMI display and a keyboard via an appropriate USB OTG adapter). Keep addresses, network names, and raw logs private.

| Command | Expected result or next step |
| --- | --- |
| `ip -br address show wlan0` | A LAN address on `wlan0`. If missing, `sudo wpa_cli -i wlan0 status` should show `wpa_state=COMPLETED` if Wi-Fi association succeeded. With association but no usable address, check the router's DHCP service and `dhcpcd`. |
| `ip route show default` | The network's default gateway, normally via `wlan0` when using Wi-Fi alone. Its absence does not necessarily prevent local access. |
| `getent ahosts octoprint.org` | On an internet-connected LAN, address results indicate ordinary DNS resolution. If this fails despite a lease, inspect `/etc/resolv.conf` locally and compare it with the DNS settings supplied by the new network. This check does not test mDNS. |
| `systemctl is-active dhcpcd avahi-daemon haproxy octoprint` | Expect `active` for each service, in order. For a service that is not active, inspect the current boot with `sudo journalctl -b -u UNIT --no-pager -n 50`, replacing `UNIT` with its name. If a connected camera is unavailable, check `systemctl is-active webcamd` separately. |
| `curl -I http://localhost/` | An HTTP response shows the local proxy is answering. A `503` points to an unavailable backend; check `octoprint` first. If local HTTP works but the leased address doesn't, investigate LAN reachability or isolation. |

## 3. Inspect or roll back offline

1. With the printer idle, shut down the Pi cleanly if possible (`sudo poweroff` on its local console or over SSH) before removing the card. Do not pull the card while the Pi is powered. If no clean shutdown path is available, avoid repeated power cuts; cutting power risks filesystem corruption.
2. On a separate computer, identify the removable `boot` partition as described in [Change Wi-Fi](change-wifi.md). Inspect `octopi-wpa-supplicant.txt` locally for an incorrect SSID, password, country, or formatting. Correct only the identified issue. Do not create a separate `wpa_supplicant.conf` on the boot volume or change the computer's own `/etc` files.
3. To roll back a failed edit, copy the private backup over `octopi-wpa-supplicant.txt` on the verified `boot` volume. On Linux, substitute your actual paths:

   ```sh
   BOOT='/path/to/mounted/boot'
   BACKUP='/path/to/private/backup-directory'
   cp -- "$BACKUP/octopi-wpa-supplicant.txt" "$BOOT/octopi-wpa-supplicant.txt" &&
     cmp -s -- "$BACKUP/octopi-wpa-supplicant.txt" "$BOOT/octopi-wpa-supplicant.txt"
   ```

   `cmp -s` exits successfully without printing credentials if the files match. The old profile is useful only where that network is still available.
4. Safely unmount the card, boot the Pi, and repeat the lease and browser checks (and the camera check if a camera is connected) in the [Wi-Fi guide](change-wifi.md). If the Pi cannot boot or the card reports read errors, stop before running repairs or reformatting; preserve the card and arrange a separate recovery of the installation.
