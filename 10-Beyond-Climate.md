# 10. Beyond climate

Climate is one module of twelve. The same `com.syu.ipc` framework fronts every
subsystem on the unit, and binding all of them is the same code with a different
module id.

Verified: **four modules bound, 210 codes registered, zero failures.**

```
connected to com.syu.ms/app.ToolkitService
module 0  MAIN:   registered 58
module 4  SOUND:  registered 26
module 7  CANBUS: registered 121
module 10 STEER:  registered 5
```

## Codes are only unique within a module

Code `2` is `U_STANDBY` on MAIN and `U_VOL` on SOUND. A client registering
across modules needs **one callback per module** — the callback receives the
code but not the module, so a shared callback cannot tell them apart.

This is the single most likely thing to get wrong when extending past module 7.

## What each module offers

### MAIN — module 0

The system and vehicle-state module. 184 constants; the useful ones:

| | Read | Write |
|---|---|---|
| Screen brightness | `U_BRIGHT_LEVEL` 31, `_DAY` 32, `_NIGHT` 33 | `C_BRIGHT_LEVEL` 10, `_DAY` 11, `_NIGHT` 12 |
| Screen off | `U_BLACK_SCREEN` 3 | `C_BLACKSCREEN` 16 |
| Standby | `U_STANDBY` 2 | `C_STANDBY` 18 |
| Reverse gear | `U_BACKCAR` 12 | — |
| Handbrake | `U_HANDBRAKE` 7 | `C_HANDBRAKE_ENABLE` 4 |
| Illumination / lights | `U_LAMPLET` 4 | `C_LAMPLET_BY_TIME` 1 |
| Button backlight RGB | `U_LAMPLET_COLOR_CTRL` 54 | `C_LAMPLET_COLOR_CTRL` 32 |
| Ignition | `U_ACC_ON` 50 | — |
| Outside temperature | `U_TEMP_OUT` 40 | — |
| Steering angle | `U_STEER_ANGLE` 41 | — |
| Parking sensors | `U_RADAR` 13, `U_RADAR_FL`…`_RR` 14–21 | — |
| Key injection | — | `C_KEY` 25 |
| Voice assistant | `U_VA_CMD` 42 | `C_VA_CMD` 20 |

### SOUND — module 4

```
C_VOL = 0   with sentinel values in the payload:
  VOL_UP -1   VOL_DOWN -2   VOL_MUTE -3   VOL_UNMUTE -4
  VOL_MUTE_SWITCH -5   VOL_SHOW_UI -6   VOL_HIDE_UI -7
U_VOL = 2
C_EQ_GAIN 1 · C_EQ_MODE 2 · C_BAL_FADE 3
```

**This is where volume lives.** The OEM bar's volume buttons produce nothing on
module 7 — they're module 4. `VOL_SHOW_UI` / `VOL_HIDE_UI` control the volume
OSD, so a replacement bar can render volume itself without the OEM overlay
appearing on top.

`U_SPECTRUM` (code 0) streams a 9-band audio spectrum. It updates ~10×/second
and floods a log; exclude it unless you want it.

### STEER — module 10

Steering-wheel control learning: `U_KEY_ADC` 1, `U_ADC` 2, `U_SCAN_ADC` 3,
`U_DETECT` 4, with `C_KEY_PRE` 0, `C_KEY_POST` 1, `C_DETECT` 2, `C_CLEAR` 3,
`C_SAVE` 4.

The unit already ships `com.syu.steer`, a dedicated SWC mapping app that drives
exactly this interface. Little reason to reimplement it.

### CANBUS — module 7, beyond climate

| Code | Constant | |
|---|---|---|
| 1031 | `U_CUR_SPEED` | road speed |
| 1032 | `U_ENGINE_SPEED` | RPM |
| 1033 | `U_GPS_ANGLE` | heading |
| 1027 / 1028 | `U_CANBUS_PM25_CAR_IN` / `_OUT` | PM2.5 sensors |
| 1004–1018 | `U_EXIST_DOOR`, `_AIR`, `_PANORAMA`, `_TEMP_OUT`, `_CAR_RADIO`, `_AIR_CONTROL` | capability flags |
| **1019** | **`U_CANBUS_FRAME_TO_UI`** | **raw MCU frame stream** |
| 1008 | `C_CANBUS_FRAME_TO_MCU` | raw send to the decoder box (page 15) |
| 1013 | `C_CANBUS_FRAME_TO_MCU_0X10` | raw frame send, variant |

That last group makes the vendor stack a **general gateway to the canbus
decoder box**, not a climate API. It is not a CAN gateway: the box translates
the vehicle bus and reports what it chooses. See
[11 Raw Frame Stream](11-Raw-Frame-Stream) and
[15 The Decoder Box Protocol](15-The-Decoder-Box-Protocol).

### Untouched

`FinalRadio` (88), `FinalBt` (107), `FinalDvd` (103), `FinalIpod` (62),
`FinalDvr` (22), `FinalObd` (6), `FinalCustomer` (12).

---

## Registered is not the same as populated

**This is the important caveat.** All 210 codes accept registration on any FYT
UIS7870 — the tables describe the *platform*. Whether a code carries data
depends on what your vehicle's CAN profile decodes.

On this WK2, measured:

| Code | Result |
|---|---|
| `U_ENGINE_SPEED` | **live** — 631–653 RPM at idle |
| `U_BACKCAR` | **live** — 1 in reverse, 0 otherwise |
| `U_LAMPLET`, `U_BRIGHT_LEVEL` | **live** — fire on headlight change |
| `U_RADAR_FMR`, `U_RADAR_FR` | **live** in reverse — but only 2 of the 8 sensors |
| `U_TEMP_OUT` | **live**, packed: bit 28 set = °F, `(v & 0xFFFF) - 1000` = tenths of a degree, 0 = no reading. See [page 15](15-The-Decoder-Box-Protocol#0x27--outside-temperature) |
| `U_STEER_ANGLE` | **fires but is inert** — static `[80, 160, 80]` through a full lock-to-lock sweep |
| `U_HANDBRAKE` | never fired |
| `U_CUR_SPEED` | never fired (vehicle was stationary throughout) |

### Two traps in that table

**Codes push on change, not on a timer.** A steady idle produces no
`U_ENGINE_SPEED` updates at all. A 20-second capture of a stationary car led to
an early — and wrong — conclusion that the telemetry codes were unpopulated.
**"Registered but silent" means "hasn't changed", not "not fitted."** Make the
signal move before you judge it.

**A code can fire faithfully and still be useless.** `U_STEER_ANGLE` delivered
93 updates during a full steering sweep and reported the same three numbers
every time. Firing is not the same as carrying data — check that the *value*
moves, not just that the callback runs.

Where a named code is inert, the signal is often still there in the raw frame
stream.
