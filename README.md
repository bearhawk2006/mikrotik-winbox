<h1 align="center">Mikrotik Winbox - RouterOS Management Client on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Mikrotik Winbox - RouterOS console, firewall rules, bandwidth test, wireless setup</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mikrotik Winbox on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://bearhawk2006.github.io/mikrotik-winbox/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Mikrotik Winbox

Mikrotik Winbox is the Windows management client for MikroTik RouterOS devices, published by MikroTik. It provides a GUI for device discovery, configuration, monitoring, and file transfer over MAC address, IP, or RoMON, with the option to run in a restricted safe mode while editing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (32-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz single core | Dual core 2 GHz or faster |
| RAM | 512 MB | 2 GB or more |
| Network | Ethernet or Wi-Fi adapter with MAC layer reachability | Same L2 segment as the router or routed IP access |
| Storage | 50 MB free | 200 MB free for exports and backups |
| Product-specific | RouterOS 6.43 or newer on the device | RouterOS 7.x with matching Winbox version |

## Recipes

### Recipe 1: Connect to a Router by MAC Address

Reach a router whose IP you do not know, using neighbor discovery.

1. Open Winbox and wait for the Neighbors list to populate.
2. Click the MAC address entry for the target device.
3. Set Login to `admin`, type the password, and choose the connection mode.
4. Click Connect and confirm the version prompt if it appears.

**Gotcha:** MAC connection only works on the same broadcast domain; a router behind another router must be reached by IP or RoMON.

### Recipe 2: Back Up and Export the Configuration

Capture a binary backup plus a readable script export before changes.

1. Go to **Files** and click **Backup** to write a `.backup` file to the router.
2. Switch to **Terminal** and run `/export file=config-export` to produce an `.rsc` script.
3. In **Files**, select both files and drag them to your desktop.
4. Store the pair together and record the RouterOS version.

**Gotcha:** A `.backup` file restores only on the same RouterOS major version and architecture; keep the `.rsc` export as the portable copy.

### Recipe 3: Add a Firewall Filter Rule

Block or permit traffic with an explicit filter entry in the forward chain.

1. Open **IP > Firewall** and select the **Filter Rules** tab.
2. Click **+**, set Chain to `forward`, and pick the protocol or address.
3. On the **Action** tab choose `accept` or `drop`, then apply.
4. Drag the rule above broader rules so it matches first.

**Gotcha:** Placing a drop rule above established/related acceptance will cut live sessions, so keep the connection-state rule near the top.

### Recipe 4: Run a Bandwidth Test Between Two Devices

Measure real throughput from one RouterOS device to another.

1. Connect to the first device with Winbox and open **Tools > B-Test**.
2. Enter the target IP under Server, keep the default user, and click Start.
3. Watch the TCP send and receive columns for stable rates.
4. Switch directions with the arrow buttons to test the return path.

**Gotcha:** A bandwidth test saturates the link and counts as traffic on the router CPU, so avoid running it on production uplinks during working hours.

### Recipe 5: Set Up a Wireless Interface and Security Profile

Bring a wireless radio up with WPA2 protection and a known SSID.

1. Go to **Wireless**, select the interface, and click **Enable**.
2. Open the **Security Profiles** tab, add a profile, set mode to `dynamic keys` with WPA2 PSK.
3. On the interface, assign the profile and set the SSID in the **Wireless** tab.
4. Apply, then scan from a client to confirm the network appears.

**Gotcha:** Changing the security profile disconnects associated clients, and on dual-band radios confirm the correct band is set before enabling.

### Recipe 6: Save and Restore a Configuration File

Move a saved configuration onto a replacement device.

1. On the source router, open **Files** and drag the `.rsc` export to Windows.
2. Connect Winbox to the new device and open **Files**.
3. Drag the `.rsc` into the file list and wait for the upload to finish.
4. Open **New Terminal** and run `/import file=config-export.rsc`.

**Gotcha:** Imports merge with existing config rather than replacing it, so reset the target with `/system reset-configuration` first if you want a clean load.

## FAQ

### Can Winbox connect over RoMON instead of MAC or IP?
​
Yes. Enable RoMON under **Tools > RoMON** and the client can reach devices several hops away through RoMON-enabled routers, which is useful when MAC broadcast does not cross a segment.
​
### What is Safe Mode and when should I use it?

Safe Mode is a checkbox on the Winbox login window. While active, changes are held and automatically rolled back if the session drops, which protects you when editing firewall or address rules remotely.

### How do I open a Winbox session from a Mac or Linux machine?

Winbox is a Windows binary. On other platforms it is typically run through Wine, with MAC discovery requiring the host adapter to be on the same layer 2 network.

### Why does Winbox show an older RouterOS version than the device reports?
​
Winbox loads the menu tree for the version it detects on connect. If the client is older than the device firmware, some menus are hidden, so update Winbox to match the RouterOS release.

## Notes

MikroTik, RouterOS, and Winbox are trademarks of MikroTik SIA. This page describes the official Windows client; RouterOS feature availability depends on the device license level and installed firmware version.

<!-- m:dfa0cd3771 -->
