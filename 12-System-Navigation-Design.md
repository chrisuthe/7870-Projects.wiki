# 12. System navigation design

This is the approved design handoff for the replacement climate/navigation UI
for the Jeep Grand Cherokee WK2 UIS7870 unit. It covers the resting bottom bar
(**2a**) and the expanded climate page (**1d**). The HTML prototype contains
earlier explorations, but those are context only and must not be built.

The future HVAC app will be linked here when it is ready. Until then, this page
is the implementation contract between the design and the
[reverse-engineered climate interface](5-Climate-Data-Codes).

## Approved screens

These are renders of the two approved prototype variants. The source HTML and
assets remain in the companion design handoff bundle.

### 2a: resting bar

![Approved 2a resting bar](images/system-navigation-2a.png)

### 1d: expanded climate page

![Approved 1d expanded climate page](images/system-navigation-1d.png)

## Constraints

- The panel is 1080 x 1920 at 160 dpi: 1 px = 1 dp.
- The resting bar is exactly 1080 x 227. This is the framework
  `navigation_bar_height`; an ordinary app cannot increase the reserved inset.
- The expanded page is 1080 x 1693 and opens over app content while the 227 px
  bar remains visible.
- Keep `com.syu.air` running underneath. The new UI is a front end, not a
  replacement climate service.
- Every tappable region is at least 96 px. The 35 px volume readout is
  intentionally display-only.
- Render reported vehicle state. Do not optimistically mutate controls after a
  command.

## 2a: resting bar

Use a `156 / 768 / 156` column grid on a `#0b0c0d` night surface:

- **Left (156 px):** HOME and BACK, two 113.5 px targets.
- **Center (768 px):** a 96 px top row and a 131 px temperature row.
  - Fixed top controls: heated wheel (210 px), adaptive slot (200 px), AUTO
    (174 px), and CLIMATE (184 px).
  - Driver and passenger temperatures each have 100 px `-` and `+` targets.
    The center value is a readout, not a button.
- **Right (156 px):** volume up and down targets with a 35 px readout strip.

The adaptive 200 x 96 slot is the only changing region:

| Outside temperature | Control |
|---|---|
| Below 32 F | FRONT DEFROST |
| 32 to about 80 F | SEAT HEAT |
| Above about 85 F | SEAT COOL |

Use a +/-3 F deadband and a minimum 30-second dwell to prevent flicker.
Never change the slot while it is being touched or within about one second of
its last tap. It is always a shortcut to a control also available on 1d.

Day mode changes luminance only; it does not change geometry. Follow the
vehicle's day/night signal rather than the clock.

## 1d: expanded climate page

The page is a vertical layout with a 34 px gutter and 1 px section dividers:

1. **Header (112 px):** Climate title, cabin/outside temperatures, and a
   130 x 96 CLOSE target.
2. **Temperature zones:** driver and passenger values, 110 x 110 `-`/`+`
   targets, and a non-interactive range readout.
3. **Fan:** 104 x 96 `-`/`+` targets and a 12-bar readout for the 15-step fan.
4. **Airflow:** four 136 px tiles: face, face + feet, feet, and feet + glass.
   These are direct idempotent setters, never a cycle.
5. **Mode:** AUTO, A/C, RECIRC, MAX A/C, FRONT DEF, REAR DEF, and SYNC.
6. **Comfort:** left/right seat heat and cooling (OFF/LOW/HIGH), plus heated
   steering wheel.
7. **Footer:** explanatory text and a `HOLD · OFF` target.

Interaction rules:

- CLIMATE opens 1d with a short upward transition; CLOSE and the back gesture
  return to 2a.
- Temperature and fan `-`/`+` change one step per tap and repeat after a
  400 ms hold delay at about 150 ms intervals.
- AUTO, A/C, RECIRC, MAX A/C, defrost, and SYNC toggle.
- Seat heat and cooling cycle OFF -> LOW -> HIGH -> OFF.
- HOLD · OFF requires about 800 ms; a single tap must not power climate off.
- Show pressed feedback on touch-down. Do not animate changing numerals.

## State and command wiring

Subscribe to module 7 and render from the reported values:

`TEMP_LEFT` (27), `TEMP_RIGHT` (28), `WIND_LEVEL_LEFT` (21), airflow flags
18/19/20, `AC` (11), `AUTO` (13), `SYNC` (62), `ACMAX` (53),
`FRONT_DEFROST` (65), `REAR_DEFROST` (16), `HOT_STEER` (66), seat heat/cooling,
climate power, cabin/outside temperature, volume, and illumination.

> **As built:** there is no cabin-temperature signal on this platform (see
> page 5), so the shipped header carries the outside reading only — and in the
> end dropped the title and the `OUT` label with it, leaving just the
> temperature.

Read codes and write command indices are different code spaces. Use the
[command table](6-Sending-Commands), not read ids, for writes. Treat `15` fan
as AUTO and `-2` temperature as LO; neither is an ordinary numeric value.
Absent hardware should be omitted rather than rendered as disabled controls.

## Visual tokens

Night surface `#0b0c0d`, ink `#f4f4f3`, divider
`rgba(255,255,255,.09)`, active amber `oklch(0.78 0.15 75)`, cool
`oklch(0.72 0.12 235)`, and warm `oklch(0.68 0.16 35)`. Day mode uses
`#eceae6` with `#16181a` ink and the day variants from the design handoff.

Use Manrope for UI text and IBM Plex Mono for micro-labels and state/numeric
readouts. There are no shadows; surface tint and borders provide separation.
The supplied airflow, defrost, and recirculation assets are final. HOME, BACK,
volume, seat, and wheel glyphs in the prototype are placeholders and must be
replaced with real icons before shipping.

## Design source

The source bundle is `design_handoff_system_navigation` in the companion
workspace. `System Navigation.dc.html` requires its adjacent `support.js` and
`icons/` directory. Open the `2a` and `1d` badges to inspect the approved
screens. The prototype is a visual reference, not production code.
