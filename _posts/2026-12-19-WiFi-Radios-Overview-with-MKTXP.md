---
layout: post
title: "Mapping Your WiFi APs with MKTXP (-wr)"
date: 2026-12-19
categories: articles
tags: [MKTXP, MikroTik, RouterOS, Python, Diagnostics, WiFi, CAPsMAN, CLI Tools, Networking]
---

The [previous post](https://akpw.github.io/articles/2026/09/06/MKTXP-2.0-Live-CLI-Diagnostics.html) covered `mktxp diag` for live RouterOS troubleshooting from the terminal — sticky wireless clients (`-cc`/`-wc`), unidentified DHCP leases (`-dc`), degraded Ethernet/SFP links (`-im`), and firewall address lists (`-al`).

The other day, during a round of WiFi tuning with a desktop scanner, a few practical annoyances came up immediately:

- **Blank or stale AP names next to BSSIDs:** when several APs broadcast the same SSIDs across virtual interfaces, a scanner shows a wall of MAC addresses and it is not obvious which physical router or virtual AP owns a given BSSID.
- **Channel and width overlap:** spotting two nearby APs sitting on the same 2.4 GHz channel, or a 160 MHz / 80 MHz 5 GHz channel stepping on another AP, means cross-referencing live channels across the whole fleet.
- **Imbalanced TX power and client load:** one AP shouting at 30 dBm with 24 clients while an adjacent AP sits at 15 dBm with 3 is easy to miss when looking at one radio at a time.
- **Missing 5 GHz beacons from station uplinks:** an AP whose 5 GHz radio runs in station mode as a wireless backhaul will not show up in an AP scanner at all — easy to mistake for a dead radio until checking the router directly.

`mktxp diag -cc -in` helps once the interface name is already known, and WinBox has all of this after clicking through `/interface/wifi`, `/caps-man/interface`, `/caps-man/configuration`, and individual monitor windows. Still, it takes several commands or tabs just to map BSSID → interface → channel, width, TX power, and client count.

Putting the entire radio table into a single read-only command was the obvious next step.

---

## Behold: `mktxp diag -wr` (`--wifi-radios`)

A new diagnostic domain for inspecting WiFi APs across a CAPsMAN controller or standalone RouterOS router in one shot:

```bash
$ mktxp diag -en MKT-CORE -wr
```

```text
+---------------+-------------------+-------------+------+------------+---------+----------+---------+------------+
|   interface   |       bssid       |    ssid     | band |  channel   |  width  | tx_power | clients |   state    |
+===============+===================+=============+======+============+=========+==========+=========+============+
| AP-Main-2G    | 02:00:00:00:01:01 |   IoT-2G    |  2g  |  1 (2412)  | 20 MHz  |  20 dBm  |    0    | running-ap |
| AP-Main-2G-2  | 02:00:00:00:01:02 |  CorpWiFi   |  2g  |  1 (2412)  | 20 MHz  |  20 dBm  |   24    | running-ap |
| AP-Lobby-2G   | 02:00:00:00:02:01 |   IoT-2G    |  2g  |  6 (2437)  | 20 MHz  |  18 dBm  |    2    |  running   |
| AP-Lobby-2G-2 | 02:00:00:00:02:02 |  CorpWiFi   |  2g  |  6 (2437)  | 20 MHz  |  18 dBm  |   14    |  running   |
| AP-East-2G    | 02:00:00:00:03:01 |   IoT-2G    |  2g  | 11 (2462)  | 20 MHz  |  15 dBm  |    0    |  running   |
| AP-East-2G-2  | 02:00:00:00:03:02 |  CorpWiFi   |  2g  | 11 (2462)  | 20 MHz  |  15 dBm  |    5    |  running   |
| AP-Office-5G  | 02:00:00:00:04:01 | CorpWiFi-5G |  5g  | 36 (5180)  | 80 MHz  |  23 dBm  |    9    |  running   |
| AP-Main-5G    | 02:00:00:00:01:03 | CorpWiFi-5G |  5g  | 52 (5260)  | 160 MHz |  23 dBm  |    4    | running-ap |
| AP-Lobby-5G   | 02:00:00:00:02:03 | CorpWiFi-5G |  5g  | 149 (5745) | 80 MHz  |  25 dBm  |    6    | running-ap |
+---------------+-------------------+-------------+------+------------+---------+----------+---------+------------+
Total WiFi radios: 9 (Clients: 64)
```

Default sorting is by band and channel, which puts the 2.4 GHz (`1 / 6 / 11`) and 5 GHz channel layout directly in order so overlaps, wide channels, and TX power mismatches stand out right away.

---

## BSSID Lookups, Sorting, and Filtering

`-wr` uses the same filter pipeline as the rest of `mktxp diag`:

```bash
# Identify which AP owns a BSSID seen in a WiFi scanner
$ mktxp diag -en MKT-CORE -wr -in 02:00:00:00:03:01

# Sort by active client count (descending)
$ mktxp diag -en MKT-CORE -wr --sort clients

# Group by SSID or interface name
$ mktxp diag -en MKT-CORE -wr --sort ssid
$ mktxp diag -en MKT-CORE -wr --sort interface

# Check active 5 GHz channels only
$ mktxp diag -en MKT-CORE -wr --band 5g --running-only
```

`--sort` supports every column: `interface`, `bssid`, `ssid`, `band`, `channel` (default), `width`, `tx_power` (descending), `clients` (descending), and `state`.

---

## Implementation Notes

- **Strictly read-only (no RF scans):** `-wr` only runs `print` and `monitor once` (addressing interfaces by `.id`). It never triggers `/interface/wifi/scan` or `/interface/wireless/scan`, so active clients are never interrupted.
- **Unified across RouterOS WiFi stacks:** collects from `/interface/wifi` (RouterOS 7.13+ / CAPsMAN v2), `/interface/wifiwave2` (RouterOS 7.x prior to 7.13), `/caps-man/interface` (legacy CAPsMAN v1, resolving SSIDs via `/caps-man/configuration` and inheriting master channels for virtual APs), and `/interface/wireless` (deduplicating BSSIDs already owned by `/caps-man/interface`).
- **Station interfaces excluded by default:** client/uplink radios (`station`, `station-bridge`, etc.) are omitted by default so a station's own MAC is not mistaken for a broadcast BSSID. Passing `--include-stations` includes them explicitly, marked as `station (<state>)` with the connected AP's BSSID from `monitor` instead of the station MAC.
- **CAPsMAN vs. individual APs:** on a CAPsMAN network, running `-wr` against the controller gives the full managed AP overview in one call; querying an individual CAP is useful for local/unmanaged interfaces such as a station uplink (`--include-stations`).

---

## Getting It

`-wr` / `--wifi-radios` is in `mktxp` `main` and will ship in **MKTXP 2.2.1** on PyPI:

```bash
# Try it from main right now
$ pipx install --force git+https://github.com/akpw/mktxp.git

# Or upgrade via PyPI once 2.2.1 is out
$ pipx upgrade mktxp
# or
$ pip install --upgrade mktxp
```

---

*For the full diagnostics reference and filter options, see the [MKTXP Diagnostics Guide](https://github.com/akpw/mktxp/blob/main/docs/diagnostics.md) or the [MKTXP GitHub Repository](https://github.com/akpw/mktxp).*
