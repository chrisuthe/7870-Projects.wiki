# 11. The raw frame stream

Register for **module 7, code 1019** (`U_CANBUS_FRAME_TO_UI`) and the vendor
stack hands you the **raw MCU serial stream** — every message the microcontroller
sends the Android side, at roughly 26 frames per second.

No root. No access to `/dev/ttyS0` (which is `system:system` and unreachable from
`adb shell`). Just an ordinary registration on a bus anyone can bind.

Paired with `C_CANBUS_FRAME_TO_MCU` (1008) for the send direction, this makes the
vendor stack a **general CAN gateway** rather than a climate API.

## Why it matters

The named `Final*` codes are a *partial* view of what the MCU already reports.
On the WK2, `U_STEER_ANGLE` is inert — but steering angle is streaming past in
the frames the whole time, and nothing in the constant tables points at it.

**If a signal you want has a named code that's silent or static, look in the
frames before concluding the vehicle doesn't provide it.**

## Frame format

```
2E <id> <len> <payload…> <cksum>
│   │     │                └── checksum: byte sum constant modulo 256
│   │     └── payload length in bytes
│   └── message id
└── 0x2E start marker
```

The checksum is **mod 256**, not a fixed total — message `2E29` produced sums of
468, 212 and 724 in one capture, all ≡ 212 (mod 256). A small sample makes it
look like a constant; it isn't.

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

**`2E 28`** — `2E 28 04 00 00 <v> 02 <cksum>`, byte sum ≡ 211. `<v>` climbed
`0x69 → 0x7B → 0x82 → 0x8C` over a ten-second reverse hold. Monotonic and
smooth — consistent with a distance. Notably the named `U_RADAR_*` codes
reported a flat `10` for that entire window.

**`2E 5A`** — gains four bytes in reverse, sum constant at 360:

```
… B3 40  08 80 01 DF
… B3 40  09 80 01 DE
… B3 40  0A 80 01 DD
```

**`2E 40`** appears only in reverse. **`2E 52`** lengthens substantially.

The working hypothesis is that all eight parking sensors stream here while the
named codes surface only a coarse summary — the same pattern as steering.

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

- **Progressive-prefix frames.** Some arrays arrive as prefixes of one another
  (`2E5A090140`, `2E5A09014000`, `2E5A0901400000`, …). Logcat truncation was
  eliminated by moving to hex, so this is either genuine vendor behaviour —
  partial arrays as a frame assembles — or a second truncation not yet found.
  Logging the raw `int[]` length alongside each frame should settle it.
- **Arrays not starting with `0x2E`** (`0037800064`, `0280280037800062`) look
  like left-truncations of the same data. Probably the same root cause.
- **Road speed.** `U_CUR_SPEED` never fired on a stationary vehicle. The method
  above should find it in the frames, using the head unit's **own GPS velocity
  as ground truth** — it already logs `vel=`, so a driving capture that records
  frames and GPS together makes the correlation self-calibrating.
