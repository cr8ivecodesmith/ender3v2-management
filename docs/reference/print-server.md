# Print server configuration

This reference describes the Raspberry Pi Zero 2 W print server running OctoPi 0.18.0. It is specific to this installation; newer OctoPi images may use different networking and camera services.

## Hardware and software

| Component | Configuration |
| --- | --- |
| Hardware | Raspberry Pi Zero 2 W, with a ribbon-connected camera and separate printed camera mount supplied. Camera operation and final mounting position are not verified. |
| Physical location | Inside the honeycomb enclosure at the front-right of the printer beside its control screen, confirmed by the previous owner. The Pi's system microSD card is separate from the printer's print-file card. |
| Storage | microSD card with a 256 MiB FAT partition labeled `boot` and an approximately 29.5 GiB ext4 partition labeled `rootfs`. On the Pi, these mount at `/boot` and `/`, respectively. |
| Operating system | Raspbian GNU/Linux 10 (Buster), 32-bit ARM (`armhf` packages); Raspberry Pi OS base image dated 2020-12-02. |
| OctoPi | `0.18.0` (`/etc/octopi_version`). |
| OctoPrint | `1.10.3` (installed package metadata). The enabled `octoprint.service` starts OctoPrint from its Python 3.7 virtual environment. The OctoPi image version and the installed OctoPrint version are independent. |

## Network configuration

| Component | Configuration |
| --- | --- |
| Wi-Fi | `wpa_supplicant` uses `/etc/wpa_supplicant/wpa_supplicant.conf`, a symlink to `/boot/octopi-wpa-supplicant.txt`. The boot file defines one active saved network and a country setting. The older `octopi-network.txt` file has no active assignments. |
| Address and gateway | `dhcpcd` is enabled with its Wi-Fi and resolver hooks. There are no active static address, gateway, or DNS overrides in `/etc/dhcpcd.conf`. NetworkManager is not installed in the inspected configuration; `systemd-networkd` is disabled. |
| DNS | `resolvconf` is configured to regenerate `/etc/resolv.conf` from network settings. The offline file contains a public resolver entry; the effective resolver after boot has not been verified. |
| Hostname and discovery | `/etc/hostname` sets `octopi`, and `/etc/hosts` maps it locally. Avahi is enabled for multicast DNS (mDNS), which supports discovery through `octopi.local` on a compatible local network. |
| Web interface | HAProxy is enabled and listens on ports 80 and 443, forwarding to services on the Pi itself. |
| Camera | `webcamd` is enabled. The configured stream uses a relative `/webcam/` path and the snapshot URL points back to the Pi. Neither endpoint requires a fixed LAN address. |
| Administrative access | SSH is enabled. A Pi login is separate from an OctoPrint login. |

DHCP allows the router to assign network settings automatically. Avahi provides a consistent local name without requiring a private DNS server. The hostname can fail if a client does not support mDNS, multicast traffic is blocked, or another device uses the same name. Use the router's current DHCP lease list to find the Pi's address in those cases.

No network mounts or enabled VPN/tunnel services were identified in the inspected configuration. Router-side reservations and client isolation depend on the network to which the Pi is connected. Keep this legacy installation on a trusted LAN; do not forward its control interfaces to the internet.

To move the print server to another network, retain DHCP and Avahi and update the saved Wi-Fi profile as necessary using the guide below.

## OctoPrint plugins

Original card running OctoPrint `1.10.3`, checked on 2026-12-04 (UTC). OctoPrint registered **28 plugins: 8 third-party and 20 bundled**. The table lists the third-party plugins only. Installed versions were cross-checked against the Python environment and OctoPrint's startup log; none were listed as disabled in the saved configuration. This does not confirm that each feature works or is compatible with OctoPrint 2.x.

| Plugin | ID | Installed version | Purpose |
| --- | --- | --- | --- |
| Arc-Welder | `arc_welder` | `1.0.0+u.bb71e8f` | Compresses sequences of G-code line moves into arcs; requires firmware arc support. |
| Bed Visualizer | `bedlevelvisualizer` | `1.1.1` | Plots the printer's bed-leveling mesh. |
| Creality-2x-temperature-reporting-fix | `ender3v2tempfix` | `0.0.4` | Works around malformed temperature reports from some Creality firmware. |
| Firmware Updater | `firmwareupdater` | `1.14.1` | Flashes supported printer controller boards; maintenance only. |
| M73 Progress Plugin | `m73progress` | `0.2.1` | Sends print progress to compatible printer firmware using `M73`. |
| Marlin EEPROM Editor | `eeprom_marlin` | `3.3.0` | Reads and edits supported Marlin firmware settings; maintenance only. |
| Resource Monitor | `resource_monitor` | `0.3.16` | Displays Pi resource usage. |
| Slicer Thumbnails | `prusaslicerthumbnails` | `1.0.8` | Displays previews embedded in G-code by a compatible slicer. |

Use **Settings → Plugin Manager** to check installed versions and enabled state after a restore. Verify compatibility before reinstalling plugins on a new image. Backup & Restore, Classic Webcam, and Plugin Manager are bundled and are not part of the third-party list.

## Version-specific resources and support

- [OctoPi 0.18.0 release notes](https://github.com/guysoft/OctoPi/releases/tag/0.18.0) describe the original operating system image.
- [OctoPrint 1.10.3 documentation](https://docs.octoprint.org/en/1.10.3/) and [release notes](https://octoprint.org/blog/2024/11/05/new-release-1.10.3/) describe the installed application version.
- [OctoPrint plugin directory](https://plugins.octoprint.org/) provides upstream plugin links. Current plugin versions and documentation may differ from the installed versions.

The handover intentionally preserves OctoPi 0.18.0, OctoPrint 1.10.3 and the recorded plugins. The current features are sufficient for the browser-based printing workflow in this guide. Dismiss routine update notifications for OctoPrint, plugins and the operating system. Do not run package or distribution upgrades merely to bring version numbers up to date.

This is a stability and recoverability choice, not a claim that the software is secure indefinitely. The Buster base is legacy software ([Debian 10 standard LTS ended June 30, 2024](https://www.debian.org/News/2024/20240615)); Python 3.7 is also past its supported lifetime. Keep the Pi on a trusted local network only, with no internet-facing access, port forwarding or remote-access tunnels. Avoid unnecessary services and internet access. If a security issue, hardware failure or compatibility problem makes the old server unsuitable, disconnect it and print directly from the printer's microSD card.

If browser-based printing needs to be restored on a supported software stack, arrange an experienced person's help with a deliberate migration using the [official OctoPi download and setup guide](https://octoprint.org/download/). Preserve the original Pi system card, make and verify a full-card image backup, and test the new installation on a separate card. See [software preservation and backups](../how-to/operate-octoprint.md#before-maintenance-or-an-upgrade). The existing card must not be overwritten just to try a newer release.

## Verification status

Baseline as of 2026-12-04:

- Hardware and installed configuration: inspected from the microSD card; software versions are from installed metadata.
- Live access: the owner confirmed SSH and the OctoPrint web interface were accessible. This does not establish that hostname resolution, DHCP leases, or resolver settings were independently checked.
- Wi-Fi profile replacement, recovery/rollback, camera preview, USB-streamed printing and individual plugin behavior: not yet verified end to end. See the [printer firmware reference](printer-firmware.md#verification-status) for printer-side checks.

## Related documentation

- [Operate OctoPrint on the Ender 3 V2](../how-to/operate-octoprint.md)
- [Connect the print server to a new Wi-Fi network](../how-to/change-wifi.md)
- [Recover an unreachable print server](../how-to/recover-print-server-network.md)
- Upstream: [OctoPi 0.18.0 release notes](https://github.com/guysoft/OctoPi/releases/tag/0.18.0), [OctoPrint Wi-Fi setup FAQ](https://faq.octoprint.org/wifi-setup), [Raspberry Pi Zero 2 W specifications](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
