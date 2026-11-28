# The decoder box protocol

The `2E` frames on [Raw Frame Stream](11-Raw-Frame-Stream) are **not CAN
frames**. The head unit never sees the vehicle's CAN bus. A canbus decoder box
sits between the two: it reads the CAN bus, translates what it finds, and talks
to the head unit over a serial line in its own small protocol. The `2E` frames
are that protocol.

So a frame type is the box's message number, not a CAN id. The values inside
are already translated: setpoints arrive in °F, the fan reports `15` for AUTO,
outside temperature is a byte with an offset. The same type numbers turn up on
other vendors' boxes, for example `0x21` is A/C information on VW Raise boxes
([smartgauges/canbox](https://github.com/smartgauges/canbox)).

Everything here comes from `com.syu.ms`, the vendor service behind the IPC
framework, pulled from the unit's `/data/app` (`base.apk`, 8,027,986 bytes)
and decompiled with jadx 1.5.1. Classes are obfuscated, so the names below
(`k0.ec`, `k0.rt`, ...) are only good for this build.

- **Verified**: observed on the WK2 (canbus id 2687350, base 374, variant 41).
- **Code**: read from the decompiled service only.

---

## The path, end to end

```
vehicle CAN --> decoder box --serial--> MCU --> com.syu.ms --> module 7 codes
                2E frames        0xE9 messages   k0.ec.U2      (U_AIR_*, ...)
                                      \
                                       `--> code 1019, raw, as received
```

**Code.** After the MCU sends the service message `0x70` (logged in Chinese
as "MCU notifies the service it no longer handles the canbus protocol"), the MCU
forwards the box's bytes untouched inside messages of type `0xE9`. `com.syu.ms`
does the rest:

1. Each `0xE9` payload is published on module 7 code **1019** exactly as it
   came, and appended to a reassembly buffer (`l0.v` for base 374).
2. The buffer is scanned for `2E`, a frame is cut at `len + 4` bytes and the
   checksum is checked.
3. A good frame is acknowledged to the box with a single `FF` byte and handed
   to the car handler's parser, `U2(buf, offset_of_type, length)`.

There is a second path, where the MCU parses box frames itself and delivers
them as `0xE3` messages that start at the type byte. **The arrays seen on the
WK2 carry the `2E` header and the checksum, so this truck is on the `0xE9`
path.**

## Frame format

```
2E <type> <len> <payload: len bytes> <ck>

ck = (type + len + every payload byte) XOR 0xFF     (low 8 bits)
```

The same rule holds in both directions: `l0.v` checks it on receive and
computes it on send. `k0.ec.w3` uses it too, for its separate OBD port. Put another way, `type + len + payload + ck` is `0xFF` mod 256.

Worked through on the live A/C frame:

```
2E 21 08 CC 0F 45 44 01 00 00 00 71
21+08+CC+0F+45+44+01+00+00+00 = 0x18E  ->  0x8E XOR 0xFF = 0x71
```

**Verified:** all 421 frames reassembled from a 20 s capture of the running
truck pass this check.

### Arrays on code 1019 are chunks, not frames

One 1019 array is one MCU message, and the box stream is cut wherever the MCU
cut it. A 27-byte `0x52` frame arrives as two arrays:

```
<2E5217FFA5001080C980C9809300BF92805D>18
<4CF88028003780006C>9
```

That explains both open questions on page 11: the "progressive prefixes" and
the arrays that don't start with `2E` are the two halves of a split frame.
Reassemble before decoding:

1. Append every array to one buffer.
2. Drop bytes up to the next `2E`.
3. Wait until the buffer holds `len + 4` bytes.
4. Check the checksum. If it fails, drop one byte and go to step 2.

Against the live capture: 497 arrays, 421 frames, 9 resyncs.

---

## Which parser runs

**Code.** Each car's handler extends `k0.mt`. The factory is
`k0.rt.i0(int canbusId)`, a single switch on `canbusId & 0xFFFF`. jadx will not
decompile it ("Method dump skipped, instructions count: 16520"). Reading the
switch from the bytecode, key **374** does `new k0.ec` and returns. The variant
plays no part in that choice. Every base-374 car gets `k0.ec`, which then
branches on the variant internally.

| | Where | WK2 |
|---|---|---|
| canbus id | `k0.ot.f8804a` | 2687350 |
| base | `id & 0xFFFF` | 374 |
| variant | `k0.ot.f8808c` = `id >> 16` | 41 |

The id is reported by the MCU. The properties `ro.fyt.canbus_id` and
`ro.fyt.canbus_type` override it when set. The choice is logged on every start
and every wake. **Verified:**

```
E/CAN: MCU Canbus ID = 374 type = 41  iTestID = -1
```

This is a different layer from `com.syu.air`'s `Car_0374_*` classes on
[Sending Commands](6-Sending-Commands). Those turn a button into a module-7
command. `k0.ec` turns that command into a box frame.

## Frame types `k0.ec` parses

Types are hex. **Code**: the parser's dispatch.

```
07 10 11 12 13 14 15 16 17 18 19 1A 20 21 22 23 24 27 28 29 30 33
40 41 42 43 44 48 49 4C 4D 4E 4F 51 52 53 54 55 56 57 58 59 5A 5D
5F 60 63
```

**Not parsed:** `0x25`, `0x26`, and `0x5C`. The WK2's box sends `0x5C` about
once a second, always `2E 5C 01 01 A1`, and the parser drops it.

Numbers go out through `rt.z0(code, value)` on module 7, the same codes an app
registers for. Strings go out through `rt.y0`. Several layouts depend on the
variant. The tables below give the variant-41 branch.

In the tables, **P0** is the first payload byte, right after `len`.

---

## `0x21` — A/C

**Code**, with the live WK2 frame
`2E 21 08 CC 0F 45 44 01 00 00 00 71` in the last column.

| Byte | Bits | Code | Name | Live |
|---|---|---|---|---|
| P0 | 7 | 10 | `U_AIR_POWER` | 1 |
| | 6 | 11 | `U_AIR_AC` | 1 |
| | 5 | 12 | `U_AIR_CYCLE` (recirculate) | 0 |
| | 3 | 13 | `U_AIR_AUTO` | 1 |
| | 2 | 62 | `U_AIR_SYNC` (DUAL polarity, page 5) | 1 |
| | 1 | 15 | `U_AIR_MAX_FRONT` | 0 |
| P1 | 7 | 18 | `U_AIR_BLOW_UP_LEFT` | 0 |
| | 6 | 19 | `U_AIR_BLOW_BODY_LEFT` | 0 |
| | 5 | 20 | `U_AIR_BLOW_FOOT_LEFT` | 0 |
| | 3–0 | 21 | `U_AIR_WIND_LEVEL_LEFT` | 15 (AUTO) |
| P2 | all | 27 | `U_AIR_TEMP_LEFT` | 69 |
| P3 | all | 28 | `U_AIR_TEMP_RIGHT` | 68 |
| P4 | 7 | 65 | `U_AIR_FRONT_DEFROST` | 0 |
| | 6 | 16 | `U_AIR_REAR_DEFROST` | 0 |
| | 3 | 53 | `U_AIR_ACMAX` | 0 |
| | 3–2 | 153 | *(unnamed)* | 0 |
| | 1 | 36 | `U_AIR_CYCLE_AUTO` | 0 |
| | 0 | 37 | `U_AIR_TEMP_UNIT` (1 = °F) | 1 |
| P5 | 6–4 | 29 | `U_AIR_SEAT_HOT_LEFT` | 0 |
| | 2–0 | 30 | `U_AIR_SEAT_HOT_RIGHT` | 0 |
| | 7 | 176 | *(unnamed)* | 0 |
| P6 | | | not read for variant 41 | 0 |
| P7 | 6–4 | 31 | `U_AIR_SEAT_BLOW_LEFT` | 0 |
| | 2–0 | 32 | `U_AIR_SEAT_BLOW_RIGHT` | 0 |
| | 7 | 66 | `U_AIR_HOT_STEER` | 0 |

- **Setpoints:** `0` becomes `-2` (the LO sentinel on page 5), `254` becomes
  `-1`, `255` becomes `-3`, anything else passes through as °F. Only `-2` has
  been seen. `-3` is presumably HI.
- `persist.fyt.reversetemp=true` swaps P2 and P3.
- `U_AIR_CYCLE_AUTO` comes from P4 bit 5 instead of bit 1 on variants 14–18.
- P6 is read only on other variants: bit 0 becomes code 177 on variants 10, 99,
  102 and 105, and on variants 31, 35 and 36 it becomes codes 411 (bit 7),
  412 (bits 6–4) and 413 (bits 2–0).
- Code 153 overlaps `U_AIR_ACMAX`'s bit. That is the vendor's layout, not a
  typo here.

Code names are from
[`U_AIR_table.txt`](https://github.com/chrisuthe/7870-Projects/blob/main/data/U_AIR_table.txt).
153 and 176 are past the end of that table.

## `0x27` — outside temperature

```
2E 27 02 <t> <unit> <ck>        live: 2E 27 02 4D 01 88
```

**Code** (variant 41):

| | Value stored in MAIN code 40 `U_TEMP_OUT` |
|---|---|
| `t = 0` | `0` (no reading) |
| `unit = 1` (°F) | `(t * 10 + 600) \| (1 << 28)` |
| otherwise (°C) | `t * 5 + 605` |

Decoding the stored value: **bit 28 is the unit flag (set = °F), not a validity
flag**. `(value & 0xFFFF) - 1000` is tenths of a degree in that unit. In °F the
box byte is the temperature + 40. The live `4D 01` is 77 − 40 = **37 °F**,
stored as `0x1000055A`.

- `U_TEMP_OUT` is published only while `persist.syu.isshowouttemp` is true
  (the default). Otherwise it is forced to 0.
- On the same path, module 7 code 388 gets `t | unit << 8`.
- **Only the °F case has been seen live.** The °C formula is from code.

## `0x28` — road speed and engine speed

```
2E 28 04 <spd lo> <spd hi> <rpm lo> <rpm hi> <ck>     live: 2E 28 04 00 00 B2 02 1F
```

**Code:** both values are little-endian. Speed goes to `U_CUR_SPEED` (1031) and
code 369, RPM to `U_ENGINE_SPEED` (1032). Live: speed 0, **690 RPM**.

Page 11 once listed this frame as "likely a distance" because it climbed in
reverse. The climbing byte is the low byte of the RPM.

## `0x29` — steering angle

Decoded on [page 11](11-Raw-Frame-Stream#decoded-2e-29--steering-angle):
little-endian signed, 0.1° per LSB. **Code:** for variant 41 the handler passes
P0/P1 to its steering routine with a range parameter of 4600.

## Other frames

**Code**, variant-41 branch. Two-byte values are big-endian unless noted.

| Type | Codes | Layout |
|---|---|---|
| `0x14` `0x15` `0x16` `0x18` `0x1A` | 426, 427, 428, 429, 496 | the payload as a string |
| `0x17` | 290–299, 385, 418, 419 | P0 bit 0 → 290, bits 7–4 → 418. P1–P7 → 291–297. P7 bit 6 → 298, bits 3–0 → 299, bits 5–4 → 385, bit 5 → 419 |
| `0x22` | MAIN 18–21 | rear parking sensors: P0–P3, through a lookup, to `U_RADAR_RL`…`_RR` on module 0, not 7 |
| `0x24` | 0–5 | doors. P0 bit 2 → 0 (hood), 6 → 1 (front left), 7 → 2 (front right), 4 → 3 (rear left), 5 → 4 (rear right), 3 → 5 (tailgate). `persist.syu.reversefrontdoor` swaps 1 and 2 |
| `0x30` | 1005 `U_CANBUS_VER` | the payload as a string |
| `0x40` | many | multiplexed settings: P0 is a sub-id (0, 1, 2, 3, 16, 32, 48, …) and the meaning of P1–P3 depends on it. Code 348 (P5 bit 5) is only for variants 19, 20 and 27 |
| `0x4D` | 281, 282 | P0P1, P2P3 |
| `0x4E` | 283, 284, 300 | P0P1, P2P3, P4 |
| `0x51` | 40, 42–44, 46–48, 67 | the **rear** climate fields: P0 bit 7 → 42 `REAR_POWER`, bit 3 → 43 `REAR_AUTO`. P1 bit 7 → 48 `REAR_BLOW_UP`, bit 6 → 46 `_BODY`, bit 5 → 47 `_FOOT`, bits 3–0 → 44 `REAR_WIN_LEV`. P2 → 40 `REAR_TEMP_LEFT` (same sentinels as 0x21). P3 bit 1 → 67 `REAR_LOCK` |
| `0x52` | 227–238, 301, 372–374, 395 | 227 = P0P1. P2 bits 7–5/4–3/2–1/0 → 228/229/230/231. P3 high/low nibble → 232/233. P4P5…P10P11 → 234–237. P12 → 238. P13P14 → 301. P15P16…P19P20 → 372–374. P21P22 → 395 |
| `0x5A` | 343–347 | P0, then P1P2, P3P4, P5P6, P7P8 |
| `0x60` | 363–368, 375, 376 | eight 16-bit values |

`0x17` also talks back. When P7 bit 7 is set and P0 bit 0 is clear, the handler
itself sends box command `0x84` with `01 01`.

The WK2's box does send `0x51`. The live frame is `2E 51 04 88 47 00 01`. Page
5 lists the rear zone as not fitted, and this frame doesn't change that. All it
shows is that the box reports one.

## What moves at idle

**Verified**, 20 s, engine running, nobody touching anything:

| Varies | Constant (one payload each) |
|---|---|
| `0x28` (RPM), `0x4D`, `0x52` (only P12), `0x5A`, `0x60` | `0x14` `0x17` `0x21` `0x22` `0x23` `0x24` `0x27` `0x29` `0x30` `0x4E` `0x4F` `0x51` `0x53`–`0x59` `0x5C` `0x5D` `0x5F` |

27 types in all. In 20 s, `0x5A` arrived 216 times, `0x60` 98, `0x52` 23,
`0x21` 20, `0x5C` 18 and `0x4D` 14. Most of the rest arrived once.

---

## Head unit to box

### Every module-7 command reaches the car handler

**Code.** `IRemoteModule.cmd(code, …)` on module 7 lands in `k0.st`. Codes
below 1000 go straight to the current handler's `Z0(code, ints, floats,
strings)`. Codes from 1000 up are handled in `k0.st` itself, and a few of those
(1003, 1005, 1040) are passed on to `Z0` as well.

The handler builds a frame starting with `0xE3` and calls `z.k.s`, which logs
`Send to Mcu Data:`. `0xE3` is the canbox marker. On the `0xE9` path `l0.v`
rewrites `E3 <type> <len> <payload>` into a real
`2E <type> <len> <payload> <ck>` and sends it to the box inside an `0xE9`
message.

### `k0.ec.Z0` for car 374

**Code.** Box frames are shown without the `E3`/`2E` and the checksum.

| `cmd` code | Payload | Box frame |
|---|---|---|
| **6** | `{a, b}` | `82 02 a b`. The climate recipe `cmd(6, {1, N})` on page 6 is `82 02 01 N` |
| 1 | `{k}` | `82 02 k 01`, then ~100 ms later `82 02 k 00`, a press-and-release pair |
| 8 | `{a}` | `CB 01 a` (wk2-climate's rear-zone commands) |
| 4 | `{t}` | `90 04 t FF 00 00` |
| **25** | `{v0, v1, v2, v3}` | `90 04 v0 v1 v2 v3`, the box's request command |
| 26 | nine values | `86 09` + the nine. Also republished as codes 525–533 and saved |
| 1005 `C_CAMERA_MODE` | `{m}` | `CF 02 …`, camera view selection |
| 24 | | nothing for the WK2. On variants 10, 62, 63, 99, 100, 102, 103, 105 and 106 it writes a raw `2E 33 05 …` frame three times to a separate port the code logs as `OBD Write-->` |

Most other codes below 27 (5, 7, 9–13, 15–18, 20–23) map to one `E3` frame
each in the same way (`C8`, `CA`, `DF`, `DD`, `D6`, `CE`, `84`, …).

The handler also sends requests of its own: `90 04 29 00 00 00`,
`90 04 30 00 00 00`, `90 02 24 00`, `90 02 17 00` and `90 02 4F 00`.

### A raw send exists: code 1008

**Code.** `cmd(1008, ints)` (`C_CANBUS_FRAME_TO_MCU`) is handled in `k0.st`,
not the car handler. For canbus id 2687350 it puts `0xE3` in front of `ints`
and sends that through the same `z.k.s` call, so the `2E` and the checksum are
added for you. `cmd(1008, {0x90, 0x04, 0x27, 0, 0, 0})` should go out exactly
like code 25.
Other ids differ: id 0 uses `0xE9`, and fourteen listed ids write the bytes
unframed. **Not yet tried on the vehicle.**

### Asking the box for a message

**Verified 2026-11-28**, truck running. Code 25 with `v0 = 0x25`, then
`v0 = 0x26`, 8 s apart:

- **Nothing arrived in reply to either request.** `0x25` and `0x26` were never
  seen at all.
- The box's slow types (`0x14`, `0x17`, `0x22`–`0x24`, `0x27`, `0x29`, `0x30`,
  `0x4E`, `0x51`, `0x53`–`0x59`, `0x5D`, `0x5F`) appeared once each, 2–18 s
  after the first request. Without a capture that sends no requests, there's
  no telling whether the request caused that or it is the box's normal slow
  cycle.

Requests for `0x21` and `0x27` in earlier runs the same day didn't produce a
dedicated reply either.

---

## Cabin temperature

**No box message carries it.** None of the types above has a cabin-temperature
field for base 374. `com.syu.canbus` has an "in-car temperature" label
(`车内温度`, `str_274_inter_temp` and `str_274_inter_temp_sensor`), but only
for car 274 (`Callback_0274_DJ_XP1_ACCORD7`, Honda Accord 7). There is nothing
equivalent for 374.

A route outside the head unit, **not verified on a WK2**: the JL Wrangler
forum's
[CAN-C / CAN-IHS / UDS thread](https://www.jlwranglerforums.com/forum/threads/jeep-hacking-can-c-can-ihs-uds-reverse-engineering.82139/)
reports the HVAC module answering UDS on request id `0x783` / response `0x503`,
with ReadDataByIdentifier `0xD01E` returning cabin temperature as one byte in
°F with an offset of about 54. That is a JL, not a WK2.

The head unit has Bluetooth and USB host, so an app could read an OBD adapter
that reaches CAN-IHS. On Chrysler vehicles of this era CAN-IHS is often said to
be on OBD pins 3 and 11 at 125 kbps. That needs checking on the WK2. A 2015 WK2
has no security gateway.
