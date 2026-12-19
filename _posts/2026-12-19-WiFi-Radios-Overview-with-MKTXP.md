---
layout: post
title: "Mapping Your WiFi Fleet in One Command with MKTXP (-wr)"
date: 2026-12-19
categories: articles
tags: [MKTXP, MikroTik, RouterOS, Python, Diagnostics, WiFi, CAPsMAN, CLI Tools, Networking]
---

In the [previous post](https://akpw.github.io/articles/2026/09/06/MKTXP-2.0-Live-CLI-Diagnostics.html), we walked through `mktxp diag` for answering live network questions from the terminal — finding sticky clients with `-cc`/`-wc`, surfacing unidentified DHCP leases with `-dc`, catching degraded Ethernet/SFP links with `-im`, and so on.

The other day I was doing a round of WiFi optimizations across a multi-AP MikroTik setup and noticed a gap.

I had a desktop WiFi scanner open (showing every beacon in the air: BSSID, SSID, RSSI, channel, width, standard), and immediately ran into the usual multi-AP headache:

- Half the rows broadcast the same SSIDs across 2.4 GHz and 5 GHz, and a few BSSIDs show up with blank or stale AP names.
- Some APs are running RouterOS 7's newer `/interface/wifi` (CAPsMAN v2), while older hardware in the same house is still on legacy `/caps-man/interface` (`wireless`).
- One AP has a 5 GHz radio acting as a station uplink rather than an AP, so it doesn't show up as a 5 GHz beacon at all.

`mktxp diag -cc -in` helps once you already know which interface you're looking for, and WinBox has all the answers if you click through `/interface/wifi`, `/caps-man/interface`, `/caps-man/configuration`, and a few monitor tabs. Still, it takes multiple commands and windows just to answer a simple question: *which router owns this BSSID, what channel and width is it actually running on, and how many clients are on it right now?*

So why not have the entire radio picture laid out in a single command?

---

## Behold: `mktxp diag -wr` (`--wifi-radios`)

Pointing `-wr` at a CAPsMAN controller (or any standalone RouterOS AP) pulls every AP radio and virtual AP into one table — BSSID, SSID, band, channel/frequency, channel width, TX power, active client count, and state:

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

By default, radios are ordered by band and channel, which immediately shows your 2.4 GHz (`1 / 6 / 11`) and 5 GHz channel plan side by side — along with any accidental channel overlap, mismatched TX power, or overloaded AP.

---

## Everyday Queries: BSSID Lookups, Sorting, and Filtering

Because `-wr` plugs into the same `mktxp diag` filter pipeline, a few quick flags turn it into an instant companion to any WiFi scanner:

```bash
# Identify which AP owns a mystery BSSID seen in a WiFi scanner
$ mktxp diag -en MKT-CORE -wr -in 02:00:00:00:03:01

# See which radios carry the most clients right now
$ mktxp diag -en MKT-CORE -wr --sort clients

# Group by SSID or interface name
$ mktxp diag -en MKT-CORE -wr --sort ssid
$ mktxp diag -en MKT-CORE -wr --sort interface

# Audit active 5 GHz channels only
$ mktxp diag -en MKT-CORE -wr --band 5g --running-only
```

`--sort` accepts any column in the table: `interface`, `bssid`, `ssid`, `band`, `channel` (default), `width`, `tx_power` (descending), `clients` (descending), and `state`.

---

## Under the Hood: Read-Only and Mixed-Fleet Safe

A few design details matter when you run this against a live network:

1. **Zero RF scanning, zero dropped clients:** `-wr` only uses read-only `print` and `monitor once` API queries (addressing each interface by `.id`). It never invokes `/interface/wifi/scan` or `/interface/wireless/scan`, so connected clients are completely unaffected.
2. **Works across all four RouterOS WiFi stacks:**
   - `/interface/wifi` (RouterOS 7.13+ and CAPsMAN v2)
   - `/interface/wifiwave2` (RouterOS 7.x prior to 7.13)
   - `/caps-man/interface` (legacy CAPsMAN v1 — resolving SSIDs from `/caps-man/configuration` and inheriting active channel info from master interfaces for virtual APs)
   - `/interface/wireless` (standalone legacy wireless — automatically deduplicating BSSIDs already reported authoritatively by `/caps-man/interface` on the same router)
3. **Station interfaces aren't mislabeled as APs:** Station-mode interfaces (wireless uplinks/bridges) are excluded by default so a client radio's own MAC address is never confused with a broadcast BSSID. Pass `--include-stations` when you *do* want to inspect them alongside APs — they show up clearly marked as `station (<state>)` with the connected AP's BSSID rather than their own MAC.

> **Tip:** On CAPsMAN deployments, run `-wr` against your **CAPsMAN controller** for a single-table view of all managed APs with live channels, SSIDs, and client counts. Query individual CAPs directly when you want to inspect local/unmanaged interfaces (like a station uplink with `--include-stations`).

---

## Try It Out

`-wr` / `--wifi-radios` is in `mktxp` `main` (and upcoming `2.2.1` release):

```bash
# Upgrade via pipx or pip
$ pipx upgrade mktxp
# or
$ pip install --upgrade mktxp
```

Point `mktxp diag -en <router> -wr` at your CAPsMAN controller or AP and see your entire WiFi layout in one shot.

---

*For the full diagnostics reference, filters, and configuration options, visit the [MKTXP Diagnostics Guide](https://github.com/akpw/mktxp/blob/main/docs/diagnostics.md) or the [MKTXP GitHub Repository](https://github.com/akpw/mktxp).*
