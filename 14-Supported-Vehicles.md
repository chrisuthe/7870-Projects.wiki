# Supported vehicles

Which cars [wk2-climate](https://github.com/chrisuthe/wk2-climate) expects to
work on once multi-vehicle support lands, and why the list is so short.

> **Status: in development.** The released app supports the WK2 Grand Cherokee
> only. Everything below describes what the multi-vehicle build is designed to
> accept. **The WK2 Grand Cherokee has been tested on a real vehicle, and an
> owner has confirmed a 2019 Cherokee (KL) works fully**
> ([#10](https://github.com/chrisuthe/wk2-climate/issues/10)). Every other car
> on this page is *expected* to work, not known to.

---

## How the app knows what car it is in

The head unit reports its own canbus setting on module 7, read code **1000**.
It arrives unprompted about 40 ms after a client registers for it. The value is
a packed pair: the low 16 bits are the protocol base, and the high 16 bits are
the vehicle variant. See [Climate Data Codes](5-Climate-Data-Codes).

```
2687350 = 0x290176   base 374 (0x176), variant 41   CAR_PA_GrandCherokee_14_22
```

This is the canbus selection made in the head unit's own settings. If it is
wrong for your car, the app is wrong too, so fix it there.

## Why only one canbus family

Each vehicle profile in `com.syu.air` has its own `sendCmd`. It decides how a
command index becomes a frame on the bus. The profiles do not agree:

| How the profile sends a command | profiles |
|---|---|
| one frame: `sendInt(7, 6, {1, index})`, nothing else | **2** |
| a press frame, then a delayed release frame | 125 |
| one frame with a different command code (0, 1, 2, 3, 12, 22, 24, 32) | 37 |
| one frame whose command code comes from a field | 11 |
| code 6, but a different payload | 8 |
| several frames, or a different format depending on the id | 35 |
| other calls in the send path | 3 |
| no `sendCmd(int)` of its own | 7 |

The first row is the one verified on hardware ([Sending Commands](6-Sending-Commands)),
and it is the only one the app sends. A car whose profile uses any other format
gets **no bar at all**: the factory bar stays, and nothing is sent to the car.
Sending the right index in the wrong frame is not a near miss. On a
press-and-release car, sending only the press could plausibly leave a button
held down. That is untested, and it is a good reason not to try.

A profile also has to declare at least **driver temperature up and down**, plus
**A/C or fan**. Otherwise the replacement bar would take away more than it
gives.

## The list

All of these use the PA canbus box, base protocol **374**.

### Profile `Car_0374_PA_Jeep_Wrangler`

The class name is misleading: 58 vehicles share it. Commands the profile
declares: A/C, AUTO, recirculation, both temperatures, fan, front and rear
defrost, sync, climate power, heated and ventilated front seats, heated wheel,
and four direct airflow modes. The setup questions decide which of the comfort
controls your car actually has.

**Jeep**

| vehicle | id | status |
|---|---|---|
| Grand Cherokee 2014–2022 (WK2) | 2687350 | **tested** |
| Grand Cherokee 2014–2022, amplified audio | 5308790 | expected |
| Cherokee 2014–2022 (KL) | 2621814 | **owner-confirmed** ¹ |
| Cherokee 2014–2022 (KL), amplified audio | 5243254 | **owner-confirmed** ¹ |
| Wrangler 2018–2020 (JL), high trim | 1704310 | expected |
| Wrangler 2018–2020 (JL), low trim | 1638774 | expected |
| Gladiator 2020–2023 | 5374326 | expected |
| Gladiator 2020–2023, amplified audio | 5439862 | expected |

¹ A 2019 Cherokee with dual-zone climate and no cooled seats, in daily use for
two weeks with no problems ([#10](https://github.com/chrisuthe/wk2-climate/issues/10)).
The report doesn't say which of the two ids the car has. Both share the same
climate commands. MAX A/C on both is the synthesized one (see below).

**RAM**

| vehicle | id | status |
|---|---|---|
| RAM 2013–2018, high trim | 1573238 | expected |
| RAM 2013–2018, low trim | 1507702 | expected |
| RAM 2013–2018, low trim, 4 windows | 5177718 | expected |
| RAM 2020, high trim | 1835382 | expected |
| RAM 2020, low trim | 1900918 | expected |
| RAM 2022, high trim | 2097526 | expected |
| RAM 2022, low trim | 2163062 | expected |

**Dodge and Chrysler**

| vehicle | id | status |
|---|---|---|
| Durango 2010 | 1966454 | expected |
| Durango 2013–2018, high trim | 1442166 | expected |
| Durango 2013–2018, low trim | 1376630 | expected |
| Challenger 2008–2014 | 2818422 | expected |
| Chrysler 300C 2011–2022 | 2752886 | expected |

**GM**

| vehicle | id | status |
|---|---|---|
| Cadillac Escalade 2013 | 2359670 | expected |
| GMC 2013 | 2031990 | expected |

**Ford.** Most models come in three variants: standard, `Amp` (amplified
audio) and `CD`.

| vehicle | ids (standard / Amp / CD) | status |
|---|---|---|
| F-150 2014 | 3015030 / 4391286 / 3539318 | expected |
| F-150 2020 | 3080566 / 4456822 / 3604854 | expected |
| F-250 | 2425206 | expected |
| F-450 | 2490742 | expected |
| F-650 | 2556278 | expected |
| Super Duty 2008 | 5046646 | expected |
| Super Duty 2016 | 4850038 / 4981110 / 4915574, low trim 5112182 | expected |
| Super Duty 2021 | 3342710 / 4718966 / 3866998 | expected |
| Expedition 2017 | 3277174 / 4653430 / 3801462 | expected |
| Expedition 2021 | 3211638 / 4587894 / 3735926 | expected |
| Explorer 2019 | 2883958 / 4260214 / 3408246 | expected |
| Mustang 2015 | 3932534 / 4784502 / 3998070 | expected |
| Focus 2018 | 3146102 / 4522358 / 3670390 | expected |
| Fusion 2022 | 2949494 / 4325750 / 3473782 | expected |

**Other**

| vehicle | id | status |
|---|---|---|
| `CAR_PA_SONOTEC_13` (vendor's name; vehicle unknown) | 2294134 | expected |

### Profile `Car_0374_PA_Jeep_All`

A minimal profile: A/C, recirculation and both temperatures, nothing else. The
bar shows A/C and CLIMATE above two temperatures, and there is no fan control.

| vehicle | id | status |
|---|---|---|
| `CAR_XP1_ZiYouGuang` (Jeep, Chinese-market name) | 374 | expected |
| `CAR_XP1_ZiYouGuang_H` | 65910 | expected |

## What differs between them

- **MAX A/C.** The Grand Cherokee accepts a native MAX A/C command (index 15)
  that its profile does not declare. That was found by sweeping the vehicle, so
  it is used on the two Grand Cherokee ids only. The rest get a synthesized
  MAX A/C: the fan to its top, airflow to face, A/C and recirculation on and
  both temperatures to LO, from the ordinary commands. Pressing it again puts
  everything back; changing any of those yourself ends MAX without restoring.
  Not yet tried on a car without the native command.
- **Comfort controls.** Seat heat, seat cooling and the heated wheel are in the
  profile for every car in the first group. Whether your car has them is a trim
  question, so the app asks once at setup. A control you say you don't have
  never appears.
- **Rear climate.** None of these profiles declares rear-zone commands, so no
  supported car gets the rear page yet.

## If your car is not listed

The app recognises that it does not know your car and stays out of the way:
no bar, nothing sent. The setup screen shows your canbus id, base and variant.
Reporting those, along with what the car is, is how a car gets added. Adding a
new send format needs someone with that car to test it.

If your car *is* listed and something is wrong, the same report helps: the id,
and what you pressed and what happened.
