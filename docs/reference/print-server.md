# Print server configuration

## Observed on the microSD card

The server is a Raspberry Pi Zero 2 W. It previously ran with a camera, which the owner removed for the initial network test. The card was inspected offline during recommissioning without changing its files.

| Component | Observed configuration |
| --- | --- |
| Storage | The removable card has a 256 MiB FAT partition labeled `boot` and an approximately 29.5 GiB ext4 partition labeled `rootfs`. On the Pi they mount at `/boot` and `/`, respectively. |
| Operating system | Raspbian GNU/Linux 10 (Buster), 32-bit ARM (`armhf` packages). The boot image marker identifies the Raspberry Pi OS base dated 2020-12-02. |
| OctoPi | `0.18.0`, from `/etc/octopi_version`. |
| OctoPrint | `1.10.3`, from installed package metadata. The enabled `octoprint.service` starts OctoPrint from its Python 3.7 virtual environment. The OctoPi release notes describe the original image, not the currently installed OctoPrint version. |
| Wi-Fi | `wpa_supplicant` uses `/etc/wpa_supplicant/wpa_supplicant.conf`, a symlink to `/boot/octopi-wpa-supplicant.txt`. The boot file contains one active saved network and a country setting. The older `octopi-network.txt` file has no active assignments. |
| Address, gateway, DNS | `dhcpcd` is enabled and its Wi-Fi and resolver hooks are installed. No active static address, gateway, or DNS override was found in `/etc/dhcpcd.conf`. `/etc/resolv.conf` contains a public resolver entry at rest; it is writable on a normally mounted system and `resolvconf` is configured to regenerate it from network settings. Verify that this happens on boot rather than editing the file preemptively. NetworkManager was not found; `systemd-networkd` is disabled. |
| Hostname and discovery | `/etc/hostname` sets `octopi`, and `/etc/hosts` maps it locally. Avahi is enabled for multicast DNS (mDNS), the local-network mechanism behind `octopi.local`. This should work on the same LAN where clients support mDNS and multicast traffic can pass. If the name fails, use the router's DHCP lease list to find the address. A second device named `octopi` can cause a name conflict. |
| Web interface and camera | HAProxy is enabled and configured to listen on ports 80 and 443, forwarding to services on the Pi itself. The configured camera stream uses a relative `/webcam/` path, and the snapshot URL points back to the Pi. The `webcamd` service is enabled. No fixed LAN address is required by these endpoints. |
| Recovery access | SSH is enabled in the installed system. It is useful only after the Pi joins the LAN and if you have the existing Pi login. This is separate from the OctoPrint login. |

No network mounts or enabled VPN/tunnel services were found in the configuration examined. Router-side reservations, client isolation, and runtime behavior cannot be determined from the card. Keep the legacy installation on a trusted LAN; do not forward its ports to the internet.

## Recommissioning decision

Keep DHCP and Avahi. The saved profile appeared to match the current network, so no Wi-Fi edit was needed for the initial test. If the profile does not match the next household's network, back up and edit only `octopi-wpa-supplicant.txt` on the `boot` partition.

- [Change Wi-Fi](../how-to/change-wifi.md)
- [Recover network access](../runbooks/recover-print-server-network.md)
- Upstream: [OctoPi 0.18.0 release notes](https://github.com/guysoft/OctoPi/releases/tag/0.18.0), [OctoPrint Wi-Fi setup FAQ](https://faq.octoprint.org/wifi-setup), [Raspberry Pi Zero 2 W specifications](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
