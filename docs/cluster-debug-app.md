# ClusterDebug (`com.byd.clusterdebug`) — cluster command surface

> **FIRMWARE-DERIVED / UNCONFIRMED ON CAR. ANALYSIS ONLY.**
> Everything below comes from statically decompiling `ClusterDebug.apk` pulled from the
> local `system.img`. Nothing here has been run, sent, or verified on the car, and this
> document is **not** an instruction to do so. All "safe"/"dangerous" tags are best-effort
> judgements from Chinese UI labels in the firmware; treat them as provisional.
>
> **NEVER send opcodes 1, 2, 3, 4, 5, or 41** (known-dangerous, per project memory —
> confirmed in this APK, see table). Analysis found **additional** dangerous opcodes too
> (deliberate crash signals, stress tests, warning-light manipulation). Do not send any
> opcode on the car.

## Source artifacts

- APK: `(local analysis dir)/clusterdebug/ClusterDebug.apk`
  (from `/system/priv-app/ClusterDebug/ClusterDebug.apk`, 4.7 MB)
- Native cluster lib: `(local analysis dir)/clusterdebug/libBydCluster.so`
  (from `/system/lib64/libBydCluster.so`, 29.5 MB — Qt rendering engine, aarch64, not stripped)
- jadx decompile: `(local analysis dir)/clusterdebug/jadxout/`
- apktool (manifest): `(local analysis dir)/clusterdebug/apktoolout/`

## Bottom-line verdict

**No.** ClusterDebug does **not** expose a sanctioned way to render *custom* text, numbers,
an arbitrary image, or an arbitrary test pattern on the cluster.

Two reasons:

1. **The command channel carries no custom payload.** Every cluster command the app sends is
   `AutoContainerManager.sendInfo(1000, <opcode>, "")` — the data argument is **always the
   empty string**. The opcodes only toggle *built-in* behaviours; there is no "show string X"
   or "draw image Y" opcode. (Verified: the only two `sendInfo` call sites, in `MainActivity`
   and `SecondActivity`, both pass `""`.)
2. **The only data-carrying path is raw CAN-frame injection** — forbidden by project rules and
   dangerous regardless (see "Path B" below).

What ClusterDebug *does* offer is a set of opcodes that make the cluster render **built-in**
content without CAN injection. The single most interesting one for a future (off-limits here)
display test is **opcode 212 — "light up the cluster screen without sending CAN messages
(for hardware test)"**, which is literally a sanctioned screen-on self-test. But it shows
firmware-canned content, not anything we supply, and its reachability is uncertain (see
"Reachability").

## Architecture — two paths to the cluster

The app is tiny: `MainActivity`, `SecondActivity`, `ClusterDebugService`, `BroadcastReceiverCAN`.

### Path A — `AutoContainerManager.sendInfo(1000, opcode, "")`  (the opcode channel)
- `MainActivity` and `SecondActivity` build buttons; each click calls
  `mAutoContainerManager.sendInfo(1000, opcode, "")`.
- `AutoContainerManager` is a **system framework service** (`android.os.AutoContainerManager`,
  obtained via `getSystemService("auto_container")` / `AutoContainerManager.init()`), not code
  in this APK. `TYPE = 1000`.
- Wrapped in `try { … } catch (SecurityException)` — i.e. the call is permission-gated.
- The opcode→action meaning is **variant-dependent**: the app defines three different opcode
  tables (`infoListInit` for Di3/Di4, `infoListInit_Di5`, `infoListInit_R`) plus an extra set
  in `MainActivity`, keyed off `apps.setting.product.inswver` and `ro.build.car.series`.
  **The same number means different things on different firmware** (e.g. opcode 49 = "switch
  normal ADAS scene" on Di6/R but "show only system GPU usage" on Di5; opcode 86 = "crash
  stress-test ON" on Di3/4 but "switch HUD level-1 menu" on R/Di6). Any safe/dangerous tag is
  only valid once the Dolphin's exact `inswver` is known.

### Path B — raw CAN injection via `BYDAutoTestDevice`  (DANGEROUS)
- `SecondActivity`'s "广播报文" (broadcast message) button starts `ClusterDebugService`, which
  registers `BroadcastReceiverCAN` for the broadcast action **`com.byd.cluster.spi`**.
- An inbound broadcast with a String extra `normal` or `wholeFrame` (comma-separated hex
  bytes) is parsed to a `byte[]` and sent as:
  `BYDAutoTestDevice.getInstance(ctx).set(new int[]{-1442840049}, eventValue)`
  where `eventValue.bufferDataValue = those bytes`.
- Feature id `-1442840049 = 0xAA00020F`.
- This is **arbitrary CAN-frame injection into the instrument bus**. It is the *only* way to
  push custom bytes, but it is CAN injection — explicitly off-limits and unsafe. Not a
  "display text" facility.

### Native lib
`libBydCluster.so` is a Qt-based rendering engine. It contains only generic Qt symbols
(`QPainter::drawText`, `drawTextItem`, …) — no exported/app-reachable "render custom text",
"self-test", or "test-pattern" API, and the `sendInfo` type-1000 dispatch is not even in this
lib (it lives in the cluster service reached over the `AutoContainerManager` binder). So the
lib adds no safe custom-display entry point.

## Permissions (`AndroidManifest.xml`)

- `android.permission.BYDAUTO_INSTRUMENT_COMMON`  ← cluster access
- `android.permission.BYDAUTO_TEST_SET`           ← needed for `BYDAutoTestDevice.set` (Path B)
- `android.permission.BYDAUTO_BODYWORK_COMMON`
- `INTERACT_ACROSS_USERS_FULL`, `SYSTEM_ALERT_WINDOW`, `RECEIVE_BOOT_COMPLETED`, `INTERNET`,
  `ACCESS_WIFI_STATE`

These `BYDAUTO_*` permissions are BYD vendor permissions, almost certainly `signature`/
`privileged`-level. ClusterDebug ships in `/system/priv-app` and is platform/BYD-signed.

## Reachability (unknown, flagged)

- Path A `sendInfo` is guarded by a `SecurityException` catch and needs the `BYDAUTO_*`
  privileged perms + the `auto_container` system service. **Unknown** whether an ordinary
  installed app or `adb shell` can obtain it; a non-platform-signed caller most likely
  **cannot** and would hit `SecurityException`. Unconfirmed.
- Path B requires `BYDAUTO_TEST_SET`. The `com.byd.cluster.spi` receiver is `exported="true"`,
  so another on-device component could in principle broadcast to it — but the service only
  runs after being started, and this is CAN injection (do not pursue).

## Opcode map — `sendInfo(1000, opcode, "")`

Tags: **SAFE?** = cosmetic/diagnostic, built-in content, no CAN, no custom payload (still
unconfirmed on car). **DANGER** = never send. **DISPLAY** = makes the cluster render
something (subset of SAFE? that is display-relevant). Labels translated from firmware
Chinese. Where variants differ, the variant is noted.

### `MainActivity` set (gated by inswver / car.series)

| Opcode | Firmware label (translated) | Tag |
|---|---|---|
| 0 | Host **resume** cluster video stream | SAFE? (restores normal) |
| 1 | Host **disconnect** cluster video stream (blanks cluster video) | **DANGER** (1–5 forbidden) |
| 14 / 15 | FPS overlay on / off | SAFE? DISPLAY (shows numbers) |
| 19 / 20 | OSD sequence-frame on / off | SAFE? DISPLAY (built-in frames) |
| 36 | adb screenshot / dump | SAFE? (read-only capture) |
| 49 / 50 | switch normal / SR ADAS scene (Di6.0) | SAFE? DISPLAY |
| 86 / 87 | switch HUD level-1 / level-2 menu (Di6.0) | SAFE? |
| 222 / 223 | last-50 km avg consumption, old UI / new UI (Di6.0) | SAFE? DISPLAY (numbers) |
| 108 / 109 | force new / old UI (Di5, dynasty/ocean) | SAFE? DISPLAY (cosmetic) |
| 200 / 201 | Eth0 UDP capture on / off | SAFE? (diagnostic, no display) |
| 204 / 205 / 224 / 225 | SR-debug ADAS source switches (Di5.0/5.1) | SAFE? DISPLAY |
| **212** | **light up cluster screen WITHOUT sending CAN (hardware test)** | **SAFE? DISPLAY — strongest candidate** |
| 218 / 219 | cluster screen-recording on / off | SAFE? |
| 257–268 | indicator-lamp groups off/on (lights / ADAS / dual-mode / other / 261) | **DANGER** (manipulates warning/indicator lamps) |
| 278 / 279 | show R4 race mode / Nürburgring race mode | SAFE? DISPLAY (cosmetic) |

### `SecondActivity` set — `infoListInit` (Di3.0 / Di4.0 / 6125f / DiLink50F_LC)

| Opcode | Label (translated) | Tag |
|---|---|---|
| 0 | host resume cluster video stream | SAFE? |
| 1 | host disconnect cluster video stream | **DANGER** |
| 2 | **all warning lamps ON** | **DANGER** |
| 3 | **all warning lamps OFF** | **DANGER** |
| 4 | **all warning lamps blink 4 Hz** | **DANGER** |
| 5 | all warning lamps per actual CAN message | **DANGER** (1–5 forbidden set) |
| 6 / 7 | day / night mode | SAFE? DISPLAY |
| 8 / 9 | classic / tech theme | SAFE? DISPLAY |
| 10, 11, 24–28 | dashboard auto-refresh test modes (100/20/35/200/500/1000 ms; off) | DANGER-ish (refresh stress; avoid) |
| 12 / 13 | show / hide ADAS | SAFE? DISPLAY |
| 14 / 15 | FPS on / off | SAFE? DISPLAY |
| 16 / 17 / 18 | full-screen cast on / half-screen cast on / cast off | SAFE? DISPLAY (projects host video) |
| 19 / 20 | OSD sequence-frame on / off | SAFE? DISPLAY |
| 21 / 22 / 23 | vehicle type EV / hybrid / fuel | DANGER-ish (changes powertrain UI semantics) |
| 29 / 30 / 31 | switch to 8.8" / 12.3" / 10.25" panel | SAFE? DISPLAY (layout) |
| 32 / 33 | 3D ADAS self-refresh on / off | SAFE? |
| 34 / 35 | Di3.0 / Di4.0 (mode select) | unknown |
| 36 | Qt screenshot / adb screenshot / dump surfaceflinger | SAFE? (read) |
| 37 / 38 | set log level DEBUG / INFO | SAFE? |
| 39 | **simple navigation** (built-in demo nav) | SAFE? DISPLAY |
| 40 | dump some info | SAFE? (read) |
| 41 | **stress test ON ("do NOT click on a real car")** | **DANGER** (forbidden set; explicit in-firmware warning) |
| 42 | stress test off | SAFE? (but only relevant after 41) |
| 43 / 44 | prompt-info refresh 1 s / per actual message | SAFE? DISPLAY |
| 45 / 46 | show / hide ADAS self-learning result | SAFE? DISPLAY |
| 47 / 48 | ADAS debug mode on / off | SAFE? |
| 49–52 | GPU/CPU/RAM usage overlays (various) | SAFE? DISPLAY (numbers/text overlay) |
| 53 | 2D ADAS switch | SAFE? DISPLAY |
| 77 / 78 | debug 1 s interval-protection off / on | DANGER-ish (removes a rate guard) |
| 86 / 87 | **crash-problem stress test on / off** | **DANGER** |
| 91 | **Fatal signal 6 (SIGABRT)** — force-crash cluster | **DANGER** |
| 92 | **Fatal signal 11 (SIGSEGV)** — force-crash cluster | **DANGER** |
| 54–76, 79–85, 88–90, 93–99 | empty / unused in this variant | n/a |

### `SecondActivity` set — `infoListInit_Di5` (Di5.0)

Same 0–53 as above (8/9 = minimalist/fashion themes; 29–31 empty). Additional:

| Opcode | Label (translated) | Tag |
|---|---|---|
| 54 / 55 | crosswalk show / hide | SAFE? DISPLAY |
| 56 / 57 / 58 | smart-cruise green / white / off animation | SAFE? DISPLAY |
| 59–70 | parking slot 1–6 show / hide | SAFE? DISPLAY |
| 71 / 72 / 73 | search-parking animation 1 / 2 / off | SAFE? DISPLAY |
| 74 / 75 / 76 | load no skin / skin 1 / skin 2 | SAFE? DISPLAY (theme) |
| 77 / 78 | debug 1 s interval-protection off / on | DANGER-ish |
| 83 / 84 / 85 | force Denza UI / force Dynasty UI / UI by model | SAFE? DISPLAY |
| 88 / 89 | car-body image off / on | SAFE? DISPLAY |
| 90 | show ocean classic dashboard | SAFE? DISPLAY |
| 91 / 92 | **SIGABRT / SIGSEGV force-crash** | **DANGER** |
| 100–107 | cpu/gpu/ram test mode + load inc/dec | DANGER-ish (resource stress) |

### `SecondActivity` set — `infoListInit_R` (R-series)

Same 0–5 forbidden lamps; 6/7 day/night; 8/9 classic/tech; 14–23 as above. Additional/moved:

| Opcode | Label (translated) | Tag |
|---|---|---|
| 24–30 | dashboard auto-refresh modes + off | DANGER-ish (refresh stress) |
| 49 / 50 | switch normal / SR ADAS scene | SAFE? DISPLAY |
| 54–76 | crosswalk / cruise anim / parking slots / search anim / skins | SAFE? DISPLAY |
| 77 / 78 / 79 | car-body image off / load 1 / load 2 | SAFE? DISPLAY |
| 80 / 81 | debug 1 s interval-protection off / on | DANGER-ish |
| 86 / 87 | switch HUD level-1 / level-2 menu | SAFE? |
| 90 / 91 | **SIGABRT / SIGSEGV force-crash** | **DANGER** |

> NOTE on the three `infoListInit*` methods in `SecondActivity`: in the decompiled bytecode
> they are **defined but not invoked** from `onCreate` (which only adds the "broadcast message"
> button). They are retained here as the authoritative firmware documentation of the opcode
> semantics. The live buttons users actually get are: `MainActivity`'s list (Path A) and
> `SecondActivity`'s single CAN-broadcast button (Path B).

## If a future on-car test were ever sanctioned (NOT run here — suggestion only)

The least-invasive, display-relevant, no-CAN candidate is **opcode 212**
("light up cluster screen without CAN — hardware test"), reached via Path A:

```
# SUGGESTION ONLY — DO NOT EXECUTE. Requires BYDAUTO_INSTRUMENT_COMMON + platform signature.
# Conceptually: AutoContainerManager.sendInfo(1000, 212, "")
```

Caveats that keep this unconfirmed/risky:
- Opcode 212 appears only in `MainActivity`'s list; its meaning assumes a specific `inswver`.
  On the Dolphin the mapping is **unknown** until `inswver` is read offline.
- It shows firmware-canned content, not anything we supply — so it does **not** satisfy the
  "custom text / numbers / image" goal; it is at best a screen-on self-test.
- Reachability from a non-platform app or adb is unconfirmed (likely `SecurityException`).
- There is **no** safe opcode that accepts our own text or image; the only payload-carrying
  path is CAN injection (Path B), which is forbidden.

## What stays unknown

- The Dolphin's exact `inswver` / `car.series`, hence which opcode table actually applies.
- Whether any opcode is reachable without BYD platform signing (SecurityException gate).
- The server-side implementation of `sendInfo` type 1000 (lives in the cluster service /
  framework, not in this APK or `libBydCluster.so`).
- Exact behaviour of several ambiguous opcodes (34/35, 54–99 gaps) on the Dolphin.

## Reiterated safety

- **Never send opcodes 1, 2, 3, 4, 5, 41** — and additionally never send any crash opcode
  (SIGABRT/SIGSEGV), any stress/refresh test (10, 24–28, 41, 86/87, 100–107), warning/indicator
  lamp manipulation (2–5, 257–268), or powertrain-type changes (21–23).
- **Never** use the `com.byd.cluster.spi` / `BYDAutoTestDevice.set(0xAA00020F, …)` CAN-injection
  path.
- This analysis is firmware-derived and unconfirmed; nothing here authorizes action on the car.
