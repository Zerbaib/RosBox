<img src="images/rosbox.png" width="96" align="right" alt="RosBox icon">

# RosBox

**RosBox** is a desktop client for MikroTik RouterOS v7 that looks and feels like the classic Winbox 3 from the Windows 95 era: a simple, dense, gray interface, drawn pixel by pixel.

It connects like the real Winbox, with the **Winbox protocol** on TCP 8291. The RouterOS API and SSH are not needed. It also speaks **MAC-Telnet** for a console over layer 2, without an IP address.

This repository only holds the releases. Download RosBox from the [Releases](../../releases/latest) page.

![RosBox: Interface List as a tree and a terminal](images/screenshot.png)

## Download

Go to the [latest release](../../releases/latest) and take the file for your system:

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `rosbox-vX.YY.exe` |
| Linux (64-bit) | `rosbox-vX.YY` |

**Windows:** the `.exe` runs alone, nothing to install. Windows SmartScreen may warn about an unknown publisher the first time: click *More info*, then *Run anyway*.

**Linux:** the program needs SDL2, OpenSSL and libssh2. On Debian / Ubuntu:

```sh
sudo apt install libsdl2-2.0-0 libssl3 libssh2-1
chmod +x rosbox-vX.YY
./rosbox-vX.YY
```

## Updates

RosBox updates itself. At startup the login screen checks this repository for a newer release. When there is one, an **Update available: vX.YY** button appears. One click downloads the new version, checks it (SHA-256 of the release file, HTTPS with certificate check), replaces the program in place and restarts it. No extra file is left next to the program.

If the program sits in a folder you can't write to (for example `C:\Program Files` or `/usr/bin`), the update can't replace it: move it to a folder of your own, or download the new version by hand.

Behind a proxy, set the `HTTPS_PROXY` environment variable (for example `http://proxy:3128`).

## Features

- Login window with **Neighbors** (MNDP discovery of MikroTik devices on the LAN) and **saved routers**, like Winbox

![Login window with the neighbors list](images/screenshot-login.png)

- Every Winbox menu of RouterOS v7, in movable, resizable windows with minimize and maximize buttons, and a **Windows** list in the top bar
- Windows opened from a submenu have a tab per entry (Filter Rules, NAT, Mangle, Raw...)

![IP > Firewall submenu](images/screenshot-menus.png)

- Lists refreshed live, sortable, with a Find box, flags, icons, `// comment` lines like Winbox, and the Interface List shown as a tree (VLANs under their parent)
- Firewall rules with action icons and **Bytes / Packets** counters

![Firewall Filter with tabs, icons and counters](images/screenshot-firewall.png)

- Interface window with a live Tx/Rx graph, port speed, max rates and totals

![Interface ether1 with its traffic graph](images/screenshot-interface.png)

- **Log** with an icon per topic (error, warning, firewall, DHCP, account...) and Auto Scroll

![Log window](images/screenshot-log.png)

- Add, edit, enable, disable and remove entries; only changed fields are sent to the router. Fields with several values (DNS servers, VLAN IDs...) get one box per value with `-` and `+` buttons, yes/no fields are checkboxes

![DNS Settings with several servers](images/screenshot-dns.png)

- **New Terminal**: the RouterOS console over Winbox (8291), or over MAC-Telnet when the router has no IP
- Torch on interfaces, RouterOS package updates from Quick Set and the top bar
- **Demo mode**: a fake router with realistic data, to try RosBox without hardware

## Router setup

RosBox talks to the router on TCP port 8291, like Winbox. The Winbox service is on by default, so most routers work as they are.

If RosBox can't connect, check the service from a RouterOS terminal (WebFig, SSH, serial console, or a RosBox MAC-Telnet terminal: type the router's MAC address in Connect To):

```
/ip service print
```

The `winbox` line must not be marked `X` (disabled) and its port must be 8291. If it was changed:

```
/ip service enable winbox
/ip service set winbox port=8291 address=""
```

`address=""` allows every address. To keep Winbox on your admin network only, put that network instead, for example `address=192.168.10.0/24`.

Also check:
- The firewall accepts TCP 8291 on the input chain from your PC (the default configuration accepts it from the LAN)
- Your user's group has the `winbox` policy (`/user group print`)
- For MAC-Telnet and the Neighbors list: `/tool mac-server set allowed-interface-list=LAN` and `/ip neighbor discovery-settings set discover-interface-list=LAN`

MAC-Telnet carries the console unencrypted after login (that is how the protocol works): use it on a trusted LAN, for recovery.

## Saved routers

Like Winbox, RosBox never writes next to the program. Saved routers live in the per-user data folder, encrypted (AES-256-GCM, key derived from your user account):

| System | File |
|---|---|
| Windows | `%APPDATA%\RosBox\Addresses.cdb` |
| Linux | `~/.local/share/RosBox/Addresses.cdb` |

Untick **Keep Password** to save an entry without its password.

## Usage from the command line

```sh
rosbox                         # login screen
rosbox 192.168.88.1 admin      # prefill host and user
rosbox --demo                  # fake router, no network needed
```

## Limitations

- Some interactive tools (Ping, Traceroute, Bandwidth Test, IP Scan...) are in the menu but not implemented yet
- Over a MAC connection, only the terminal is available
- RouterOS versions before 6.43 are not supported over Winbox and MAC-Telnet

## Credits and licenses

The Winbox, MAC-Telnet and MNDP code is a new implementation in C, based on public research by [Margin Research](https://margin.re/2022/2/mikrotik-authentication-revealed), [winbox-terminal-protocol](https://github.com/subixonfire/winbox-terminal-protocol) and [tikoci/m2ir](https://github.com/tikoci/m2ir).

Fonts: Ubuntu and Ubuntu Mono (Ubuntu Font Licence 1.0, © Canonical Ltd.).

MikroTik, RouterOS and Winbox are trademarks of MikroTik. RosBox is not affiliated with MikroTik.
