# NeoPhoenix for the Flint 2

> **Flint 2 (GL-MT6000)** firmware. Other routers: [Beryl 7 (GL-MT3600BE)](https://github.com/misal1337/gl-mt3600be-openwrt), [Beryl AX (GL-MT3000)](https://github.com/misal1337/gl-mt3000-openwrt). The images are not interchangeable.

Open-source firmware for the **GL.iNet Flint 2 (GL-MT6000)** home router: OpenWrt with a clean, familiar web interface. No GL.iNet software and no cloud services: the router contacts only what you turn on. Free, with updates from this page's releases.

> 1.16 is the first release for this router. It is built from the same source as the Beryl 7 and Beryl AX firmware, but has not been run on a Flint 2 yet. Please report what you find under [Issues](../../issues).

## Features

### Internet
- **Up to four Internet connections at once**: the WAN port, the WAN/LAN 1 port (both 2.5G), the Wi-Fi repeater and USB tethering or a 4G/5G modem. Put them in order with WAN Priority; when one fails, the next takes over
- **WAN/LAN 1** is a LAN port at first; make it a second WAN in Settings > Internet > Gateway Ports, and back again
- **Hotel Wi-Fi repeater** with captive-portal login pages, shared with every device
- **USB Ethernet adapters** become extra LAN ports when plugged in
- **IPv6 Passthrough**, hardware NAT (PPPoE included), Smart Queues, Access Point and DMZ modes, Zapret Unblocking

### Dashboard
- Name and logo of each provider, addresses, uptime, port speeds, health bars for 31 days and an Internet chart
- **Speed test** on each connection with a history, Wake on LAN, topology map, clients with device pictures

### Wi-Fi
- **Wi-Fi 6, 4×4 on both bands (AX6000)**: up to 4804 Mbps on 5 GHz at 160 MHz and 1147 Mbps on 2.4 GHz
- DFS channels, Channel AI to pick the clearest channel, fast roaming (802.11r/k/v), a one-click IoT network
- The Wi-Fi country is set from your Internet location after a reset

### VPN and remote access
- **Tailscale** (official build), **AmneziaWG**, **WireGuard**, **OpenVPN**, with Route All and Kill Switch switches
- **Dynamic DNS** with SSL certificates, and WAN Access to the web page

### Network and security
- Guest and IoT networks, VLANs, firewall zones and policies, VPN routes
- Region Blocking, Parental Controls, Ad Blocking, encrypted DNS
- File Sharing from a USB drive: Samba, DLNA and WebDAV

### Management
- One-click firmware updates from this repository, a setup wizard, scheduled restart, LED night mode
- Pages that fit phone screens, full LuCI and a root web terminal

## Install

1. Download `flint2-neophoenix-sysupgrade.bin` from [Releases](../../releases) and check its SHA-256.
2. From GL.iNet firmware: connect your PC to **LAN 2, 3 or 4** (not WAN or WAN/LAN 1). Hold **Reset** while powering on until the LED flashes blue 6 times and turns solid white, set your PC to **192.168.1.2/24**, open **http://192.168.1.1** and upload the file.
3. Open **https://192.168.8.1** and set a password.

Do not flash an OpenWrt file called `factory.bin` on this router: it is for OpenWrt's own bootloader. Later updates install from the dashboard. Recovery and going back to GL.iNet firmware: [docs/recovery.md](docs/recovery.md).

## How this repository works

NeoPhoenix has one source, in the [Beryl 7 repository](https://github.com/misal1337/gl-mt3600be-openwrt). This repository builds the Flint 2 image from it (the tag in `SOURCE`) and holds the Flint 2 releases. The Flint 2's dashboard updater looks for its updates here.

## Credits

The web interface is based on Cortex from [g2425g-openwrt](https://github.com/dtechterminal/g2425g-openwrt) (GPL-2.0). Built on [OpenWrt](https://openwrt.org). Licensed under GPL-2.0. "Flint" is a GL.iNet product name, used only to identify the hardware; not affiliated with GL.iNet, Tailscale, Amnezia or any ISP. Logo: [Phoenix logo concept](https://www.magnific.com/free-vector/phoenix-logo-concept_7335796.htm), designed by Freepik.
