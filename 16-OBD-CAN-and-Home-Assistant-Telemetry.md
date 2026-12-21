# 16. OBD-II, CAN Bus & Home Assistant Telemetry

Notes from wiring live powertrain, body, and trip telemetry from a **2015 Jeep
Grand Cherokee WK2 EcoDiesel (3.0L V6)** into an Android launcher on the UIS7870
head unit and publishing it to **Home Assistant** via **MQTT 5.0 Discovery**.

Everything below was **verified on live hardware** using an **OBDLink MX+**
(`STN2255 v5.10.3`) over Bluetooth RFCOMM SPP alongside the head unit's
`com.syu.ms` CANbus decoder box (`18DRG_GD250115`). Where a value or DID is
still unverified or rejected by the vehicle, it is explicitly marked.

---

## Hardware & Bus Access

On a **2015 WK2** (pre-2018, no Security Gateway Module), the standard 16-pin
OBD-II DLC exposes **both** vehicle CAN buses directly to an **OBDLink MX+**
(`STN2255`):

| Bus | DLC Pins | Bitrate | STN Command | Passive IDs Observed | UDS `22F190` Responders |
|---|---|---|---|---|---|
| **CAN-C** (Powertrain) | 6 & 14 | 500 kbps (11-bit) | `STP 33` / `ATSP6` | **36** unique IDs | `7E0` (PCM → `7E8`), `7E1` (TCM → `7E9`) |
| **CAN-IHS** (Interior / Body) | 3 & 11 | 125 kbps (11-bit) | `STP 53` | **49** unique IDs | *none* (11-bit or 29-bit) |

> **Bluetooth SPP note:** The OBDLink MX+ requires an authenticated/secure
> RFCOMM SPP socket (`createRfcommSocketToServiceRecord` with UUID
> `00001101-0000-1000-8000-00805F9B34FB`). Only fall back to insecure SPP for
> older ELM327 clones.

> **Fast init:** Sending `ATSP6` (ISO 15765-4 CAN 11/500) before `0100`
> connects immediately on WK2 CAN-C instead of waiting through `ATSP0`
> auto-search. Give the initial `0100` up to 8 seconds on cold wake.

---

## Standard OBD-II Mode `01` (CAN-C 500 kbps)

The 2015 WK2 EcoDiesel PCM (Bosch EDC17C79) advertises **55 supported Mode `01`
PIDs** across blocks `0x00`–`0x80`:

```
01, 04, 05, 0B, 0C, 0D, 10, 13, 1C, 1F, 20, 21, 24, 30, 31, 33, 3C,
40, 41, 42, 46, 49, 4A, 4F, 51, 5C, 5D, 5E, 60, 61, 62, 63, 65, 68,
69, 6A, 6B, 6D, 6F, 70, 71, 73, 77, 78, 7A, 7F, 80, 81, 82, 83, 85,
88, 89, 8B, 8F
```

Verified live signals:

| PID | Signal | Formula / Notes |
|---|---|---|
| `0101` | DTC Count & MIL | `A & 0x7F` count, `(A & 0x80) != 0` MIL |
| `0104` | Engine Load | `A * 100 / 255` (%) |
| `0105` | Coolant Temp | `A - 40` °C → °F |
| `010B` + `0133` | True Turbo Boost | `(MAP_kPa - Baro_kPa) * 0.1450377` PSI (snap minor idle vacuum `>-0.6` to `0.0`) |
| `010C` | Engine RPM | `((A * 256) + B) / 4` |
| `010D` | Vehicle Speed | `A * 0.6213712` MPH |
| `010F` | Intake Air Temp | `A - 40` °C → °F |
| `0142` / `ATRV` | Battery Voltage | `((A * 256) + B) / 1000` V (fallback to adapter `ATRV`) |
| `0146` | Ambient Air Temp | `A - 40` °C → °F |
| `015C` | Engine Oil Temp | `A - 40` °C → °F |
| `015E` | Engine Fuel Rate | `(((A * 256) + B) / 20) * 0.264172` GPH |
| `0178` | EGT Bank 1 | Byte `A` is 4-bit sensor support mask; first active 16-bit pair `((hi*256+lo)/10 - 40)` °C → °F |

**Not supported in Mode `01` on 2015 WK2 EcoDiesel:** `0x2F` (Fuel Level) and
`0xA6` (Odometer).

---

## UDS Mode `22` Findings

Probing with `ATH1` and no `ATCRA` filter on `22 F1 90` (VIN) showed that only
**`7E0` (PCM → `7E8`)** and **`7E1` (TCM → `7E9`)** respond on CAN-C. Neither
11-bit (`620`, `641`, `625`, `63B`, `740`) nor 29-bit (`18DA40F1`, `18DA60F1`,
`18DAC7F1`, `18DA98F1` on `STP 34` / `STP 54`) answered `22 F1 90` in default
session.

| Module | Request | Response | Status |
|---|---|---|---|
| **TCM (ZF 8HP70)** | `ATSH 7E1`, `ATCRA 7E9`, `22 50 43` | `62 50 43 <A>` | **Verified live** — Transmission Fluid Temp: `A - 40` °C → °F (observed 54 °F cold start → 180 °F warm). |
| **PCM (EDC17C79)** | `ATSH 7E0`, `ATCRA 7E8`, `22 20 06` | `62 20 06 00 0E` | **Unverified / not kPa oil pressure** — returned `0x000E` (14) at 649 RPM idle. Dropped from live reporting until matched against EVIC. |
| **PCM (EDC17C79)** | `7E0` `22 20 1F`, `22 10 0B`, `22 02 1B`, `22 20 12` | `7F 22 31` | Rejected (Request Out Of Range). |

Always restore `ATSH 7DF` and `ATCRA` (clear filter) in a `finally` block after
any UDS query so Mode `01` polling is never disrupted.

---

## Passive CAN Broadcast Findings

Because body/cluster modules on the 2015 WK2 do not answer default-session UDS
over the OBD-II port, passive broadcast frames on **CAN-C (`STP 33`)** and
**CAN-IHS (`STP 53`)** are the cleanest source for cluster/body telemetry.

### Verified passive frames

| Bus | CAN ID | Sample Payload | Decoded Signal |
|---|---|---|---|
| **CAN-C (500k)** | **`0x310`** | `00 B9 00 00 19 46 1F 07` | **Odometer** in bytes `4..6`: `0x19461F` = `1,656,351` × 0.1 km = `165,635.1 km` = **`102,920.9 mi`** (exact match to 102,921 mi EVIC; requires **no bus switch**). |
| **CAN-IHS (125k)** | **`0x3D2`** | `19 46 1F 01` | **Odometer** in bytes `0..2`: same 24-bit tenths-of-km value as `0x310`. |
| **CAN-C & CAN-IHS** | **`0x3E0`** | `00 31 43 34 52 4A 46 43` | **VIN** ASCII prefix (`1C4RJFC...`). |
| **CAN-IHS (125k)** | **`0x350`** | `06 1D 10 07 EA 0C 14` | **Clock / Date** (`SS MM HH YYYY-hi YYYY-lo MM DD`). |

### Safely grabbing one passive frame with `ATMA`

On ELM327 / STN2255, `ATMA` streams indefinitely until interrupted. To read a
single filtered frame without stalling Mode `01` polling:

1. Ensure target bus (`STP 33` or `STP 53`), enable headers (`ATH1`), and set
   the hardware filter (`ATCRA 310`).
2. Send `ATMA\r` and read until the first complete non-empty line (or ~1.2 s
   timeout).
3. Immediately send `\r` to abort `ATMA` and drain until `>` returns.
4. Restore `ATH0`, `STP 33`, `ATSH 7DF`, and `ATCRA` in `finally`.

### Open passive candidates (captured, not yet matched to EVIC)

From the live 85-ID capture (36 CAN-C + 49 CAN-IHS), notable frames still to
match against live EVIC readings for **TPMS (4 corners)**, **Oil Pressure**,
**Oil Life %**, and **Windows**:

- CAN-IHS `0x328` (`20 41 00 20 00 20 00 20`), `0x33A`, `0x332`, `0x248`, `0x252`, `0x3A0`
- CAN-C `0x334`, `0x2A8`, `0x2F8`, `0x2E0`, `0x2E1`

---

## Hybrid with `com.syu.ms` (`MODULE_CANBUS = 7`)

Rather than switching the OBDLink MX+ to MS-CAN for doors and cabin climate,
the launcher binds directly to `com.syu.ms` (`MODULE_CANBUS = 7`, same IPC
described in [4 The IPC Framework](4-The-IPC-Framework)):

- **Doors (`doors_open`):** Subscribes to `U_DOOR_ENGINE` (`0`), `U_DOOR_FL`
  (`1`), `U_DOOR_FR` (`2`), `U_DOOR_RL` (`3`), `U_DOOR_RR` (`4`), `U_DOOR_BACK`
  (`5`). Updates fire immediately on state change — even before OBD connects —
  and trigger an immediate MQTT publish.
- **HVAC Setpoint (`cabin_temp_f`):** Subscribes to `U_AIR_TEMP_LEFT` (`27`),
  `U_AIR_TEMP_RIGHT` (`28`), and `U_AIR_TEMP_UNIT` (`37`).
- **Gotcha on `18DRG_GD250115`:** Update code `42` (`U_AIR_TEMP_OUT`) reports
  `1` on this Raise/SimpleSoft box (not an outside temperature). Use OBD-II
  `0146` for `ambient_temp_f` instead.

---

## Background Polling & Home Assistant MQTT 5.0

### Background polling cadence

Keeping a single shared `ObdClient` singleton alive in the launcher process
avoids reconnect delays and keeps both the floating speedometer and Home
Assistant fed while Maps or Music is in the foreground:

- **Foreground (Vehicle Gauges open):** Fast PIDs every ~450 ms, slow PIDs
  every ~2 s, UDS + passive CAN every 15 s.
- **Background (Home / Maps / Music):**
  - Speed (`010D`): **350 ms** (floating speedometer)
  - Fast powertrain (`rpm`, `boost`, `fuel_rate`): **2.5 s** (feeds live
    `TripTracker` distance, fuel used, MPG, and peak boost)
  - Slow telemetry + UDS (`7E1 225043` trans temp) + passive CAN (`0x310`
    odometer): **15 s** (aligned with the 15 s MQTT publish interval)

### Zero-dependency MQTT 5.0 Discovery

Configured via `Settings.Global` (no rebuild required):

```bash
adb shell settings put global jeep_mqtt_broker 10.0.2.6:1883   # or tls://host:8883, or "off"
adb shell settings put global jeep_mqtt_protocol 5             # 5 (default, MQTT 5.0) or 4 (3.1.1)
adb shell settings delete global jeep_mqtt_user                # optional
adb shell settings delete global jeep_mqtt_pass                # optional
```

**MQTT 5.0 wire notes** (differences vs 3.1.1 when writing a lightweight raw
socket publisher):
- `CONNECT` uses protocol level `0x05` and requires a `0x00` Properties length
  byte immediately after the 2-byte keepalive.
- `PUBLISH` (QoS 0) requires a `0x00` Properties length byte immediately after
  the UTF-8 topic string and before the payload.
- `CONNACK` is **not** a fixed 4 bytes — brokers return CONNACK properties, so
  you must decode the Variable Byte Integer remaining length and drain the full
  packet body, checking `body[1] == 0x00` (Success).

### One-shot read-only bus scanner

To re-run the 10-second passive + UDS bus census on live hardware without
logcat ring-buffer rolloff (since `SyuBridge` logs `CAN_RX` at ~35 Hz):

```bash
adb shell settings put global jeep_obd_scan 1
# restart launcher or reconnect OBD, wait ~20s, then:
adb shell settings put global jeep_obd_scan 0
adb shell cat /sdcard/Android/data/com.chrisuthe.aaoslauncher/files/obd_scan.txt
```
