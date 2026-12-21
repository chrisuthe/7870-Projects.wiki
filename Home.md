# FYT / SYU UIS7870 head units

Reverse-engineering notes for **aftermarket Android head units** built on the
Unisoc **UIS7870** (`ums9620`) platform — the FYT hardware sold under a long
list of reseller brands.

The work was done on a 13.6" vertical "Tesla style" unit fitted to a **Jeep
Grand Cherokee WK2**. Most of it applies to any FYT UIS7870 unit; the parts that
are vehicle-specific are marked.

Everything here was **verified on live hardware**. Where something is inferred
rather than proven, it says so.

**This is the thing being replaced** — the 227px bar the OEM puts where
Android's back / home / recents would be:

![The OEM climate bar](https://raw.githubusercontent.com/wiki/chrisuthe/7870-Projects/images/oem-bar.png)

Home and Back survive at the left. Recents does not. The rest is climate and
volume, and none of it is adjustable.

> **Code, tooling and extracted data live in the repo:**
> [chrisuthe/7870-Projects](https://github.com/chrisuthe/7870-Projects)

---

## The short version

**The vendor's climate bus is reachable from an ordinary third-party app — no
root, no special permissions, no platform signature.**

```java
IRemoteModule canbus = toolkit.getRemoteModule(7);   // module 7 = canbus
canbus.register(callback, 27, 1);                    // subscribe to temp
canbus.cmd(6, new int[]{ 1, 4 }, null, null);        // temp left up
```

| | |
|---|---|
| Read the climate bus from your own app | **working** |
| Write to it — temperature, fan, A/C, seat heaters, defrost | **working** |
| Root required | **no** |
| Every control on the OEM bar mapped to its protocol codes | **done** |
| Replace the OEM bottom bar with your own UI | **feasible** |
| Enlarge the space that bar occupies | **not without root** |
| Reach the other subsystems - display, audio, vehicle state | **working** |
| Read the **raw frame stream** from the canbus decoder box | **working** |

## Findings worth knowing before you start

**The developer-options PIN may be your chipset number.** On this unit it was
**`7870`** — not on any published factory-code list, and the circulated codes
(`3368`, `8888`, `1617`) were all rejected. One data point, but free to try, and
guessing randomly on these units risks a factory reset.
→ [2 Getting Access](2-Getting-Access)

**The bar is not SystemUI.** It's `com.syu.air` creating its own window of type
`TYPE_NAVIGATION_BAR`. That single fact turns "rebuild the system UI" into
"replace an app". → [3 What Draws the Bar](3-What-Draws-the-Bar)

**Reads and writes use different code spaces.** `U_AIR_*` ids are what you
subscribe to; commands are per-vehicle indices sent under a fixed code. Sending
a read id to `cmd()` is accepted and silently discarded — which looks exactly
like a permission failure and isn't.
→ [6 Sending Commands](6-Sending-Commands)

**227px is a framework resource, not an app setting.** `com.syu.air` asks for
`MATCH_PARENT` and the ROM's `navigation_bar_height` decides. A third-party app
cannot claim an inset, so a replacement bar can draw any height but everything
past 227 covers app content. → [7 Screen Space](7-Screen-Space)

**The named codes are a partial view.** Register for module 7 code 1019 and you
get the raw serial stream from the canbus decoder box at ~26 frames/sec.
Steering angle is in there and decoded, while the code literally named
`U_STEER_ANGLE` is inert.
→ [11 Raw Frame Stream](11-Raw-Frame-Stream)

**Those frames are not CAN.** The head unit never sees the vehicle bus. A
decoder box translates it and talks to the head unit in its own `2E` serial
protocol, with a simple checksum. The vendor's parser for the WK2's box is
mapped byte by byte, including the A/C frame and outside temperature, where
bit 28 of `U_TEMP_OUT` turns out to be a °F flag.
→ [15 The Decoder Box Protocol](15-The-Decoder-Box-Protocol)

## Read in order

| Page | |
|---|---|
| [1 The Unit](1-The-Unit) | Identifying the SoC, firmware and vendor stack |
| [2 Getting Access](2-Getting-Access) | ADB past a locked developer-options PIN |
| [3 What Draws the Bar](3-What-Draws-the-Bar) | Reading the window stack to find the real owner |
| [4 The IPC Framework](4-The-IPC-Framework) | The SYU AIDL surface, transaction ids, module table |
| [5 Climate Data Codes](5-Climate-Data-Codes) | All 87 `U_AIR_*` constants and their sentinels |
| [6 Sending Commands](6-Sending-Commands) | The write recipe and the command index table |
| [7 Screen Space](7-Screen-Space) | Where 227px comes from, and what you're allowed to draw |
| [8 Root](8-Root) | What it costs, what it buys — less than you'd think |
| [9 Method and Mistakes](9-Method-and-Mistakes) | How this was found, including the wrong turns |
| [10 Beyond Climate](10-Beyond-Climate) | The other modules: display, audio, vehicle state, steering |
| [11 Raw Frame Stream](11-Raw-Frame-Stream) | The frame stream on code 1019, and how to decode a signal from it |
| [15 The Decoder Box Protocol](15-The-Decoder-Box-Protocol) | What the frames are, the vendor's parser, and the head-unit-to-box commands |
| [16 OBD, CAN & Home Assistant Telemetry](16-OBD-CAN-and-Home-Assistant-Telemetry) | Live WK2 OBD-II, UDS Mode 22, passive CAN (0x310/0x3D2), `com.syu.ms` doors/HVAC, and MQTT 5.0 Discovery |

**New to this and working on a different unit?** Start with
[9 Method and Mistakes](9-Method-and-Mistakes). The findings elsewhere are
specific to one board and one car; the errors generalise.

## Tooling

| | |
|---|---|
| [HU Probe](https://github.com/chrisuthe/7870-Projects/tree/main/probe) | Android client for the bus. No Gradle. Binds all four modules, subscribes to 210 codes, exposes a write path over a broadcast. |
| [Scripts](https://github.com/chrisuthe/7870-Projects/tree/main/scripts) | ADB helpers with a baseline / diff / restore workflow |
| [Data](https://github.com/chrisuthe/7870-Projects/tree/main/data) | Extracted constant tables |

## Current design handoff

The approved replacement for the OEM climate/navigation bar is documented in
[12. System Navigation Design](12-System-Navigation-Design). It defines the
resting 227 px bar (**2a**) and the expanded climate page (**1d**). The future
HVAC app will be linked from that page when it is complete.

## Someone built it

**[chrisuthe/wk2-climate](https://github.com/chrisuthe/wk2-climate)** is a
working replacement for the OEM bar and a full climate page, running in a Jeep
Grand Cherokee WK2. Everything on this wiki held up, with the corrections noted
below.

**[Installing a Bar Replacement](13-Installing-a-Bar-Replacement)** covers
getting one onto a stock unit — no root, no adb, no runtime permissions — plus
the two things that catch people out: the write indices are vehicle-specific,
and `com.syu.ms` force-stops background apps when the unit sleeps.

What using it on a real vehicle changed about this reference:

- **Registration notifies on *change*** and replays the vendor's cached value.
  `IRemoteModule.get` (transaction 2) is *answered* but returns nothing for
  climate codes, engine running or not — so registration is the only read path.
  A client that comes up while the vehicle is quiet sees nothing at all until
  something moves, and re-registering is how you ask again.
- **Command 2 (AUTO) is a toggle**, not the set this wiki implied. Off lands on
  fan 3 with FACE. See page 6.
- **`U_AIR_SYNC` (62) has DUAL polarity** — `1` is *independent*. Page 5 always
  said the DUAL label lights when `SYNC` is 1; that is the same fact, and it is
  easy to read past. See page 5.
- **Command 15 (MAX A/C)** drives the fan to 7 and clears AUTO as well as
  forcing recirculation and the LO sentinels.
- **There is no cabin-temperature signal.** Page 5.
- **The seat cycle is `0 -> 3 -> 1 -> 0`** — high before low, state 2 never
  visited.
- **`com.syu.ms` force-stops 27 packages on sleep** through a hidden
  `ActivityManager` API, skipping only names matching a regex in an asset inside
  its own APK. `com.syu.air` is on that list; your app will not be. This affects
  any long-running third-party app on these units, not just climate UIs —
  [the write-up](https://github.com/chrisuthe/wk2-climate/blob/main/docs/captures/2026-09-09-syu-ms-force-stop.md)
  has the mechanism and the only workaround that actually functions.

## Safety

This touches the climate control of a vehicle. All work here was done on a
**stationary, parked car**.

- Command index **16** turns the climate system **off**. On a vehicle with no
  physical HVAC controls — which includes this one — that leaves no way to
  change anything until you send it again.
- Commands **12** and **15** are macros that toggle into each other and force
  recirculation on and temperatures to a minimum sentinel.
- Take a baseline before experimenting and verify back to clean afterwards.

## Conventions

- **Verified** — observed on live hardware, usually twice by different means.
- **Inferred** — read from bytecode or reasoning, not confirmed on device.
- **WK2** — vehicle-specific. Command indices in particular differ per car.
- Pixel coordinates assume the 1080x1920 portrait panel at 160dpi, so dp and px
  are interchangeable.
