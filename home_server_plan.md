# Home Server & Rack Plan

SilverStone RM51 running Ubuntu as a **NAS + media server + local LLM server**, in a ventilated 12U cabinet, powered from **one 13 A socket**. Switch model is a placeholder (TBD).

---

## 1. Server

| Item | Plan |
|---|---|
| **Compute** | Keep current build: AMD EPYC 7402, 8 × 16 GB ECC DDR4-3200 (128 GB), RTX 3090 SUPRIM X, Noctua NH-U12S (TR4-SP3), Seasonic PRIME TX-1600 Noctua Edition. No RTX 2060. |
| **Motherboard** | Gigabyte MZ32-AR0 |
| **System drive** | Internal NVMe SSD for Ubuntu, app data and LLM models |
| **Data drive** | Start with **one 4 TB CMR NAS HDD** (e.g. WD Red Plus `WD40EFPX`), or a spare drive you already own. 5,400 RPM is enough. |
| **Mounting** | On the RM51 expansion-card retainer (3.5" cage removed to fit the 210 mm PSU). Dry-fit with SATA plugs connected and check clearance to the RTX 3090 before buying. |
| **Connection** | Onboard SATA-designated SlimSAS port + **forward** SlimSAS 4i-to-4× SATA breakout cable |
| **Protection** | No mirror for now. Keep a **separate backup** of family photos and documents. |
| **Later expansion** | TerraMaster **D4-320U** (1U, 4-bay) with one larger HDD for movies. Brand/size don't need to match the first drive. |

---

## 2. Software

| Use | Setup |
|---|---|
| **Family backups** | Samba shares with separate logins; Time Machine (Mac), File History (Windows); quotas per backup share |
| **Movies** | Jellyfin, played through the **TV app over LAN**. Direct Play = no server GPU/VRAM used, no HDMI cable needed. Any re-encoding runs as an overnight job (systemd timer + FFmpeg). |
| **Hi-fi** | MinimServer serving FLAC/DSD to LUMIN. Resampling **Off**. Standard Cat5e/Cat6 cables. 10 GbE / SFP+ do not improve audio. |
| **Local LLM** | Ollama: start with `qwen3:14b`, then try `qwen3:32b`. Check `ollama ps` shows **100% GPU**. |

---

## 3. Rack Layout (12U, ventilated, enclosed)

```text
            ┌──────────── ON TOP (wireless devices only) ────────────┐
            │  [RT-BE88U router]   [Xiaomi gateway]                   │
            │  ZBT-2 on USB extension, kept away from the router      │
            └─────────────────────────────────────────────────────────┘
                       ↕ cables through the roof cable entry
   ┌──────┬───────────────────────────────────────────────────┐
   │ U12  │ Brush panel (cables to the top)                   │
   │ U11  │ ▓▓ SWITCH PLACEHOLDER (1U, rack-mount) ▓▓         │
   │ U10  │ 2U vented shelf: [Modem/ONT] [Raspberry Pi]       │
   │ U9   │                                                   │
   │ U8   │ Reserved: D4-320U HDD enclosure (later)           │
   │ U7   │ Spare (airflow gap)                               │
   │ U6   │ 13 A PDU, outlets facing the rear                 │
   │ U5   │                                                   │
   │ U4   │ SilverStone RM51 server                           │
   │ U3   │ (RMS05-22 sliding rails, 4 posts)                 │
   │ U2   │                                                   │
   │ U1   │                                                   │
   └──────┴───────────────────────────────────────────────────┘
```

- Router, Xiaomi gateway and ZBT-2 stay **outside** the metal cabinet for wireless coverage.
- Server cables up one side, power up the other. Leave a service loop behind the RM51.

---

## 4. Power (one 13 A socket)

```text
Wall socket (13 A) ──► 13 A PDU (BS 1363 plug)
                         ├─ RM51 server (BS 1363-to-C19 cord)
                         ├─ Switch
                         ├─ Modem/ONT
                         ├─ Raspberry Pi
                         ├─ Router (up through the roof)
                         ├─ Xiaomi gateway (up through the roof)
                         └─ D4-320U (later)
```

- Keep total load **≤ 2,400 W** (HK EMSD guideline for one 13 A socket).
- No other appliances on this socket; no daisy-chained power strips.
- Measure real wall draw during a long LLM run before sizing any UPS.

---

## 5. Network

```text
Modem/ONT ──► RT-BE88U WAN
RT-BE88U LAN ──► Switch uplink
RT-BE88U LAN ──► Home PC (2.5 GbE)
RT-BE88U LAN ──► Mini PC (2.5 GbE)
RT-BE88U LAN ──► Xiaomi gateway

SWITCH PLACEHOLDER
  [1] Uplink from router     [5] TV
  [2] Server Ubuntu port 1   [6] LUMIN
  [3] Server Ubuntu port 2   [7] Raspberry Pi
  [4] Server IPMI            [8] Spare
```

### Switch requirements (TBD)

- [ ] 1U, 19-inch rack-mount (ears included)
- [ ] At least 8 × gigabit ports
- [ ] 802.1Q VLAN per port
- [ ] Fanless / quiet
- [ ] HK-compatible power (or adapter plugged into PDU)

### VLAN plan (later)

| VLAN | Name | Devices |
|---|---|---|
| 10 | Trusted | Home PC, mini PC, server Ubuntu ports |
| 20 | Media | TV, LUMIN |
| 30 | IoT | Raspberry Pi (Home Assistant), Xiaomi gateway |
| 99 | Management | Server IPMI |

> Keep the server, TV and LUMIN on the same VLAN until streaming/discovery is confirmed working across VLANs. RT-BE88U handles inter-VLAN routing (firmware 3.0.0.6.102+).

---

## 6. Shopping List

### Buy now
- [ ] 4 TB CMR NAS HDD (skip if you have a spare)
- [ ] SlimSAS 4i-to-4× SATA **forward** breakout cable
- [ ] 12U ventilated enclosed cabinet — mounting-post spacing **595–936 mm**, roof cable entry, dust filter
- [ ] SilverStone RMS05-22 rails
- [ ] 2U vented shelf
- [ ] Brush panel
- [ ] 13 A PDU with BS 1363 plug (e.g. Austin Hughes `H8UK90-13A_BS/3`)
- [ ] Switch — **TBD** (see requirements above)

### Later, only if needed
- [ ] TerraMaster D4-320U + larger HDD for movies
- [ ] Second HDD for a mirror
- [ ] UPS (sized from measured wall draw)

### Not needed
- 10 GbE / SFP+
- RTX 2060
- 20 A PDU
- Audiophile network cables
