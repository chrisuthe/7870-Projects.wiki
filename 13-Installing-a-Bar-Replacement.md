# Installing a bar replacement

How to get a third-party climate bar onto a stock UIS7870 unit, using
[wk2-climate](https://github.com/chrisuthe/wk2-climate) as the worked example.
Written for someone with a unit and an APK, not a development environment.

**No root. No adb. No wireless debugging.** Nothing on this page needs a PC.

---

## Read this first: the command indices are vehicle-specific

The read codes (`U_AIR_*`) are universal across these units — see
[Climate Data Codes](5-Climate-Data-Codes). **The write indices are not.**

wk2-climate's commands come from `Car_0374_PA_Jeep_All`, a Jeep Grand Cherokee
WK2 profile. On another WK2 with the same canbus selection they mean the same
things. **On a different vehicle they do not.** The UI will look completely
correct and send the wrong commands, and index **16** is climate power-off — on
a vehicle with no physical HVAC controls that leaves no way back until it is
sent again.

If your vehicle is not the one an app was built for, sweep the command space
first and rebuild the table: [Sending Commands](6-Sending-Commands).

---

## What the app needs from the system

Worth knowing before you install anything, because it is less than you might
expect:

| | |
|---|---|
| Root | **No.** |
| Runtime permissions | **None.** No `SYSTEM_ALERT_WINDOW`, no storage, nothing. |
| Manifest | One accessibility service, plus a `<queries>` entry for `com.syu.ms` |
| Launcher activity | **None** — see below |

The `<queries>` entry is not a permission; it is package-visibility metadata.
Without it `bindService` to the vendor toolkit **fails silently** on Android 11
and up, even though the service is exported. If you are writing your own app,
that one is a rite of passage.

The single capability it does need — `BIND_ACCESSIBILITY_SERVICE` — is granted
by you enabling the service, not by a permission prompt.

## Why an accessibility service at all

HOME and BACK have **no other route** for a third-party app. If your
replacement bar covers the factory navigation buttons, it has to provide them,
and `performGlobalAction` is the only way. An accessibility service is required
regardless, so it is also used for the overlay window — which means no
`SYSTEM_ALERT_WINDOW`, and a `TYPE_ACCESSIBILITY_OVERLAY` is a *trusted*
overlay the system does not hide during permission dialogs.

See [Screen Space](7-Screen-Space) for the window geometry.

---

## Installing

1. **Get the APK onto the unit.** A USB stick works; so does downloading it.
   `com.syu.filemanager` is preinstalled on these units and can install an APK
   directly.
2. **Allow unknown sources** when prompted.
3. **Enable the service:** `Settings` -> `Accessibility` -> the app -> on.

That is the whole configuration. Step 3 is the one that matters — the app does
nothing at all until the service is enabled.

### It has no icon, and that is deliberate

An app with no launcher activity never appears in the app drawer. For
wk2-climate the accessibility list is the **only** place it is visible.

That is also the off switch. **Disable the service and the factory bar comes
straight back**, because `com.syu.air` was never stopped or interfered with —
a replacement bar is an alternative front end, not a replacement service. No
uninstall, no reboot.

### If Settings -> Accessibility is missing

Some vendor ROMs strip or hide parts of Settings. If that screen is not
reachable, there is no way to enable the service without a PC, and you are back
to:

```
adb shell settings put secure enabled_accessibility_services \
  '<the existing list>:<your.package>/<your.Service>'
adb shell settings put secure accessibility_enabled 1
```

**Append to that list, never overwrite it.** On a typical unit it already holds
the vendor's gesture service and the launcher's — overwrite it and you break
gesture navigation. Always read it back afterwards to confirm.

---

## The thing that will bite you: `com.syu.ms` kills background apps

The vendor MCU service force-stops running packages **when the unit sleeps**,
through the hidden `ActivityManager.forceStopPackage()`. One observed sweep
took **27 packages**: `system`, most of Google's stack, Home Assistant, the
AutoLauncher, and several of the vendor's own apps.

It skips only names matching a regex compiled from an asset inside its own APK
(`assets/app_category/protected_app.txt`). **`com.syu.air` is on that list**,
which is exactly why the factory bar always survives.

This matters more than it sounds for an accessibility service: being
force-stopped also **prunes the accessibility entry** at the framework level,
and a stopped package has no process left to re-enable itself. So the bar does
not merely die — it has to be re-enabled by hand after every sleep.

Notes on what does and does not help:

- A **foreground service with an ongoing notification does not help.**
  `forceStopPackage` is unconditional; process importance, notifications and
  `mProcState` are all irrelevant to it.
- A **`deviceidle` whitelist does not help**, for the same reason. That is a
  doze exemption and this is not doze.
- **Editing the list is not possible** without root — it is an asset inside a
  system-signed APK.

The one thing that works is choosing a package name the regex already matches.
The match is an unanchored substring search over ~85 alternatives, and two of
them are wildcards (`com\.android\..` and `com\.antutu.`), so an
`applicationId` inside `com.android.*` is skipped. wk2-climate ships as
`com.android.wk2climate` for exactly this reason.

It is namespace squatting, deliberately, and the
[full write-up](https://github.com/chrisuthe/wk2-climate/blob/main/docs/captures/2026-09-09-syu-ms-force-stop.md)
has the decompiled mechanism, the trigger and the alternatives that were ruled
out.

---

## If you are building your own, not just installing one

- **Sign a release build with a stable key.** A debug-signed APK installs fine
  behind unknown sources, but an update signed with a different key fails on
  signature mismatch, and the fix is an uninstall — which loses the
  accessibility setting.
- **Increment `versionCode`.** A second build at the same code is not seen as
  an upgrade.
- **Do not disable or stop `com.syu.air`.** It is the fallback. If your overlay
  dies, or its vehicle bus goes away, the factory bar must still be there and
  usable — on a vehicle with no physical HVAC controls that is the difference
  between an inconvenience and being stuck.
- **Hide your own window when your bus is not connected.** A
  `TYPE_ACCESSIBILITY_OVERLAY` consumes every touch in its bounds, so a bar you
  cannot drive is not merely useless — it is an opaque lid over the only
  working climate UI. Removing the window hands the factory bar back.

---

## Reverting, completely

1. `Settings` -> `Accessibility` -> the app -> off. The factory bar returns
   immediately.
2. Uninstall the APK if you want it gone.

Nothing here modifies the system, the vendor apps, or any setting other than
the accessibility list. There is nothing else to undo.
