# JK-BMS Watchdog for Node-RED on Victron

> Monitors JK-BMS module availability via CAN and safely limits charging and discharging on fault — with confirmation windows, on/off-grid detection and automatic value restore.

![Flow Overview](watchdog/flow-overview-en.png)

---

## Background

This flow was developed in collaboration with [Andy / Off-Grid-Garage Australia](https://www.youtube.com/@OffGridGarageAustralia) — a mutual exchange that shaped both projects. Thanks Andy!

The core idea: if a JK-BMS module goes offline (visible via `NrOfModulesOnline` dropping), the system should immediately stop charging and discharging to prevent damage to cells that are no longer supervised. At the same time, a naive implementation triggers too easily on short CAN communication glitches — which is why this flow adds **confirmation windows** and **smart restore logic**.

---

## What it does

### BMS Module Watchdog
- Continuously monitors `NrOfModulesOnline` from the JK-BMS via CAN/D-Bus
- A **fault** is only triggered if the module count stays below baseline for **30 seconds continuously** — filters out short CAN dips
- A **clear** requires the module count to be restored for **15 seconds continuously**

### On-Grid / Off-Grid Detection
- Reads `ActiveIn/Source` to detect whether the system is currently grid-connected
- A switch to inverting (off-grid, source = 240) is only accepted after **30 seconds continuously** — guards against Modbus flicker or brief dropouts
- Return to grid/generator/shore is accepted **immediately** — safety function resumes without delay

> On off-grid systems: only the alarm is raised. Discharge is **not** limited — cutting power in an island system would cause a complete blackout, which is the more dangerous situation.

### Fault Actions (on-grid only)
| Action | Value |
|--------|-------|
| Alarm | 1 |
| CCL (charge current limit) | 0 A |
| ESS MaxDischargePower | 0 W |

### Fault Actions (off-grid only)
| Action | Value |
|--------|-------|
| Alarm | 1 |
| CCL (charge current limit) | 0 A |
| ESS MaxDischargePower | not limited |

> Discharge is not limited off-grid — cutting power in an island system would cause a complete blackout.

### Snapshot & Restore
- While no fault is active, the flow **continuously snapshots** the current CCL and MaxDischargePower values
- On fault clear or manual reset: **exact original values are restored** (not just -1)
- Fallback to -1 if no snapshot was captured yet (e.g. immediately after flow start)

---

## Flow Structure

| Group | Purpose |
|-------|---------|
| **Configuration** | Central tuning parameters (all timings in ms) |
| **Inputs** | D-Bus reads: NrOfModulesOnline, ActiveIn/Source, CCL, MaxDischargePower |
| **Logic** | BMS Watchdog, Off-Grid Detection, CCL Tracker, ESS Tracker |
| **Outputs** | D-Bus writes: CCL, MaxDischargePower, Alarm |
| **Manual Control** | Reset button with same restore logic |

### Key Function Nodes
- **BMS Watchdog** — confirmation window logic for fault and clear
- **Off-Grid Detection** — confirmation window for source detection
- **CCL Tracker** — continuously snapshots current CCL value
- **ESS Tracker** — continuously snapshots current MaxDischargePower
- **Reaction Dispatcher** — central handler: sets alarm, CCL=0, ESS=0 on fault; restores originals on clear
- **Reset Handler** — manual reset with restore logic

---

## Parameters (configurable in the Config node)

| Parameter | Default | Description |
|-----------|---------|-------------|
| Fault confirmation window | 30 000 ms | Module count must be below baseline for this duration |
| Clear confirmation window | 15 000 ms | Module count must be restored for this duration |
| Off-grid confirmation window | 30 000 ms | Source=Inverting must persist for this duration |

---

## System Paths

| Function | Victron D-Bus Path |
|----------|--------------------|
| Modules online | `com.victronenergy.battery/512` → `/System/NrOfModulesOnline` |
| Active input source | `com.victronenergy.system` → `/Ac/ActiveIn/Source` |
| CCL (charge current limit) | `com.victronenergy.settings` → `/Settings/SystemSetup/MaxChargeCurrent` |
| ESS max discharge power | `com.victronenergy.settings` → `/Settings/CGwacs/MaxDischargePower` |
| Alarm | `com.victronenergy.battery/512` → `/Alarms/...` |

---

## Design Decisions

**Why `MaxDischargePower` instead of DCL?**
Setting DCL=0 can cause the inverter to shut down entirely — on an off-grid system this means a complete blackout. `MaxDischargePower` via ESS settings achieves the same freeze effect but is less invasive: the inverter keeps running, the house stays powered from grid, and the restore path after a reset is clean and predictable.

**Why not switch the Victron operating mode?**
A mode switch goes deep into the Venus OS state machine and can cause brief supply interruptions or undefined behavior during the transition. Limiting CCL and MaxDischargePower achieves the same goal with far less system impact.

---

## Requirements

- Victron system with Venus OS and **Node-RED** installed
- **JK-BMS** connected via CAN to the Victron system
- `node-red-contrib-victron` package installed
- For ESS limiting: system must be configured with **ESS** (on-grid)

---

## Installation

1. Download the flow:
   - **[`JKBMSWatchdog_English.json`](watchdog/flow/JKBMSWatchdog_English.json)** (English)
   - **[`JKBMSWatchdog_German.json`](watchdog/flow/JKBMSWatchdog_German.json)** (Deutsch)
2. Open **Node-RED** in your browser
3. Hamburger menu → **Import** → select the downloaded `.json` file
4. Click **Deploy**
5. Review the **Configuration** group and adjust timings if needed
6. Monitor the node status displays — each function node shows its current state

---

## License

MIT — free to use, modify and share.

---

---

## Hintergrund

Dieser Flow basiert auf dem ursprünglichen BMS-Watchdog-Konzept von [Andy / Off-Grid-Garage Australia](https://www.youtube.com/@OffGridGarageAustralia) und wurde erheblich für On-Grid- und Off-Grid-Betrieb erweitert.

![Flow Übersicht](watchdog/flow-overview-de.png)

## Funktionsweise

### BMS-Modul-Watchdog
- Überwacht kontinuierlich `NrOfModulesOnline` vom JK-BMS via CAN/D-Bus
- Ein **Fault** wird nur ausgelöst, wenn der Modulzähler **30 Sekunden durchgehend** unter der Baseline liegt — filtert kurze CAN-Aussetzer heraus
- Ein **Clear** erfordert **15 Sekunden** durchgehend wiederhergestellten Modulzähler

### On-Grid / Off-Grid-Erkennung
- Liest `ActiveIn/Source` um zu erkennen, ob das System aktuell netzbetrieben ist
- Ein Wechsel zu Inverting (Off-Grid, Source = 240) wird erst nach **30 Sekunden durchgehend** akzeptiert — schützt vor Modbus-Flackern
- Rückkehr zu Netz/Generator/Shore wird **sofort** übernommen — Sicherheitsfunktion greift ohne Verzögerung

> Im Off-Grid-Betrieb: nur Alarm, **kein** Leistungslimit — ein Blackout im Inselbetrieb ist gefährlicher als kontrolliertes Weiterentladen.

### Fault-Aktionen (nur On-Grid)
| Aktion | Wert |
|--------|------|
| Alarm | 1 |
| CCL (Ladestrombegrenzung) | 0 A |
| ESS MaxDischargePower | 0 W |

### Fault-Aktionen (nur Off-Grid)
| Aktion | Wert |
|--------|------|
| Alarm | 1 |
| CCL (Ladestrombegrenzung) | 0 A |
| ESS MaxDischargePower | keine Begrenzung |

> Die Entladung wird im Off-Grid-Betrieb nicht begrenzt — ein Entlade-Stopp im Inselbetrieb würde einen kompletten Blackout verursachen.

### Snapshot & Restore
- Während kein Fault aktiv ist, werden CCL und MaxDischargePower **kontinuierlich gespeichert**
- Bei Clear oder manuellem Reset: **exakte Originalwerte werden wiederhergestellt** (nicht pauschal -1)

## Installation

1. Flow herunterladen:
   - **[`JKBMSWatchdog_English.json`](watchdog/flow/JKBMSWatchdog_English.json)** (English)
   - **[`JKBMSWatchdog_German.json`](watchdog/flow/JKBMSWatchdog_German.json)** (Deutsch)
2. **Node-RED** im Browser öffnen
3. Hamburger-Menü → **Import** → Datei auswählen
4. **Deploy** klicken
5. **Konfigurationsgruppe** öffnen und Timings bei Bedarf anpassen

## Lizenz

MIT
