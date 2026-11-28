# 11. The raw frame stream

Register for **module 7, code 1019** (`U_CANBUS_FRAME_TO_UI`) and the vendor
stack hands you the **raw serial stream from the canbus decoder box**, as the
MCU forwards it, at roughly 26 frames per second.

> **These are not CAN frames.** They are the decoder box's own protocol, with
> values already translated. The frame types, the checksum and a full decode of
> the A/C and outside-temperature frames are on
> [The Decoder Box Protocol](15-The-Decoder-Box-Protocol).

No root. No access to `/dev/ttyS0` (which is `system:system` and unreachable from
`adb shell`). Just an ordinary registration on a bus anyone can bind.

Paired with `C_CANBUS_FRAME_TO_MCU` (1008) for the send direction, this makes the
vendor stack a **general gateway to the decoder box** rather than a climate API.
It is not a CAN gateway: the box decides what it reports.

## Why it matters

The named `Final*` codes are a *partial* view of what the MCU already reports.
On the WK2, `U_STEER_ANGLE` is inert — but steering angle is streaming past in
the frames the whole time, and nothing in the constant tables points at it.

**If a signal you want has a named code that's silent or static, look in the
frames before concluding the vehicle doesn't provide it.**

## Frame format

```
2E <type> <len> <payload…> <cksum>
│    │      │                └── (type + len + payload) XOR 0xFF, low 8 bits
│    │      └── payload length in bytes
│    └── the box's message type
└── 0x2E start marker
```

This page first described the checksum as "payload plus checksum is constant
mod 256, ≡ 212 for `2E29`". That is the same rule seen from one frame type:
255 − `0x29` − `0x02` = 212. The rule above holds for every frame type, and
421 of 421 frames in a live capture pass it.

**One 1019 array is not one frame.** Each array is one MCU message, and a frame
can be split across two of them. Reassemble before decoding: see
[the method](15-The-Decoder-Box-Protocol#arrays-on-code-1019-are-chunks-not-frames).

## Decoding method

The bus is **almost entirely frozen at rest**. With the engine idling and nobody
touching anything, most message ids emit a single unchanging payload for
40 seconds. That is what makes this tractable — correlation becomes a set
difference, not statistics.

1. **Capture an idle baseline.** Engine running, no driver input, ~40 seconds.
2. **Capture with sustained states.** Hold each position ~10 seconds with clean
   pauses between. **Holds beat sweeps** — three stable plateaus make the
   correlating byte obvious where continuous motion smears it across every
   sample.
3. **Diff distinct payloads per message id.** Frozen at rest and varied during
   the action = candidate. Usually one or two ids stand out by an order of
   magnitude.
4. **Search byte order.** Big- and little-endian, signed and unsigned. Plot the
   value over time and look for the shape you drove.

Worked example — an idle baseline against a lock-to-lock steering sweep:

| id | idle | steering |
|---|---|---|
| `2E29` | **1** | **67** |
| `2E52` | 23 | 138 |
| `2E28` | 1 | 18 |
| everything else | 1 | 1 |

`2E29` was perfectly static at rest and produced 67 payloads while turning. One
candidate, no ambiguity.

## Decoded: `2E 29` — steering angle

```
2E 29 02 <lo> <hi> <cksum>
         └────┴── little-endian signed int16, 0.1° per LSB
```

| Held position | Raw | Decoded |
|---|---|---|
| full left | `4B EB` | **−530.1°** |
| centre | `10 00` | **+1.6°** |
| full right | `E4 14` | **+534.8°** |

Symmetric to ±~535° — about 1.5 turns each way, correct for a WK2. The
plateaus in the time series match the held positions exactly.

**Getting the byte order wrong looks like noise.** Decoded big-endian the same
data gives `-12289, 3068, 23541, -23568, 28651…` — plausible-looking numbers
with no structure. Little-endian gives three flat plateaus. If a candidate looks
random, try the other order before discarding it.

## Candidates: reverse

These appear or grow **only** while `U_BACKCAR = 1`.

**`2E 28`** is **not** a distance. It is road speed and engine speed, both
little-endian: `2E 28 04 <speed lo> <speed hi> <rpm lo> <rpm hi> <cksum>`
(read from the vendor parser, page 15). The byte that climbed
`0x69 → 0x7B → 0x82 → 0x8C` over a ten-second reverse hold is the RPM low byte,
`0x0269`–`0x028C` = 617–652 RPM, the idle range on
[page 10](10-Beyond-Climate). Notably the named `U_RADAR_*` codes reported a
flat `10` for that entire window.

**`2E 5A`** — gains four bytes in reverse, sum constant at 360. The last of
those bytes is the checksum, which is why the sum stays constant. The reverse
capture predates frame reassembly, and on a later idle capture every
reassembled `2E 5A` has `len = 09`:

```
… B3 40  08 80 01 DF
… B3 40  09 80 01 DE
… B3 40  0A 80 01 DD
```

**`2E 40`** appears only in reverse. **`2E 52`** lengthens substantially.

The working hypothesis was that the parking sensors stream here. The vendor
parser says otherwise: the rear sensors come from frame `0x22`, which it maps
onto MAIN's `U_RADAR_RL`…`_RR`. See page 15.

## Practical notes

**Log frames as hex, not `Arrays.toString`.** The Java form costs ~5 characters
per byte and overruns logcat's line budget on a 20-byte frame, silently
truncating the tail — which is exactly where varying bytes tend to sit. Worse,
the truncation *looks like payload variation*: identical frames logged at
different lengths get counted as distinct payloads. That produced a completely
fictional "18 distinct payloads" reading before it was caught.

**Exclude noisy codes from your subscription** rather than filtering afterwards.
`U_SPECTRUM` (module 4) fires ~10×/second and will bury a state snapshot.

## Open questions

- ~~Progressive-prefix frames~~ and ~~arrays not starting with `0x2E`~~:
  **settled.** Each 1019 array is one MCU message, and the box's stream is cut
  wherever the MCU cut it, so a frame can arrive in two pieces. Logging the
  array length showed it, for example a 27-byte `2E52` frame as an 18-byte
  array plus a 9-byte array. See
  [page 15](15-The-Decoder-Box-Protocol#arrays-on-code-1019-are-chunks-not-frames).
- **Road speed.** `U_CUR_SPEED` never fired on a stationary vehicle. The
  parser puts it in `2E 28` bytes 0–1 (page 15). The units still need a driving
  capture against the head unit's **own GPS velocity**, which it already logs as
  `vel=`.
