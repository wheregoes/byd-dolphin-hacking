# ICarInstrumentService — investigation & verdict

> **FIRMWARE-DERIVED / UNCONFIRMED ON THE CAR.** Everything here comes from static
> analysis of the offline image `system.img` (build **13.1.32.2602030.1**, Feb 2026).
> The car runs a newer build (**13.1.32.2605010.1**, May 2026). Nothing below was run
> or observed on the vehicle. Class/method names, transaction codes and the "no
> permission on the provider" finding prove only what the decompiled bytes say — not
> that a call succeeds, that the service is even hosted on the car, or that anything
> renders on the cluster. No on-car action was taken (analysis only).

> **Method / tooling note:** the earlier "string not found in the image" results were a
> false negative — `timeout` is not installed on this box (exit 127), so every
> `timeout … grep/rg` I first ran silently did nothing. Plain `rg`/`grep` (the system
> `grep` is `ugrep`) DO find the string. Byte offsets were mapped to files with
> `debugfs icheck`/`ncheck`. The string lives in **stored (uncompressed) dex** inside a
> few client APKs, which is why it is visible in the raw image at all.

## TL;DR verdict

**Dead end for the project's goal (putting custom content on the cluster). Not worth an
on-car test as a content path.**

`ICarInstrumentService` is a **cluster appearance/mode CONFIG API**, not a content
channel. Its only writers select a built-in theme, toggle the menu, set brightness, and
pick a nav display mode — all small `int`/`bool`/enum values. There is **no method that
accepts text, numbers, a bitmap, an icon, or a view**. It is a *different and strictly
more limited* surface than `BYDAutoInstrumentDevice` (which at least exposes the
`0x…` INSTRUMENT_* channel IDs for call timer / lyrics / road-name). It does **not** open
a new way to draw on the cluster.

Secondary finding: in **this** image the service has **clients but no server
implementation** found in DiCarServer or any of the ~19 APKs/jars scanned — see
"Reachability". And its brightness/menu/nav controls map onto IDs that already exist in
`BYDAutoInstrumentDevice`, so where it does anything it is a **façade over the same
path**, not a new transport — see "Comparison".

## What it actually is

Not a standalone/owner-unknown binder. It is one interface in a whole **new BYD "Car
API" SDK** under the `com.byd.car.feature.*` namespace (AAOS-Car-style:
`ICar<X>Manager` + `ICar<X>Service` AIDL + `Stub`/`Proxy`/`Default` + `IPCListener` +
`<X>Feature`/`FeatureMask` + `<X>EventIds`). Sibling services seen in the same SDK:
`light` (ambient/courtesy/external/pixel/read/starroof), `lock`
(lock/superchildlock), `maintenance` (fluid/maintenance/tire), plus (host-side)
`adas`, `cabin`, `carinfo`, `driving`, `locale`, `property`.

This is distinct from the older `com.byd.feature.*` + `BYDAuto*Device` reflection API
in the already-decompiled DiCarServer. It is a **newer front-end**, but — see below — it
rides the **same host process** (DiCarServer, pkg `com.byd.car.server`, `android.uid.system`).

### Where the string lives (byte-offset → file, via debugfs)
Embedded as a **client** SDK (stubs/proxies/manager only) in:
- `/system/app/TelenavHere/TelenavHere.apk` (HERE/Telenav nav, 315 MB)
- `/system/priv-app/Cota/Cota.apk` (23 MB — decompiled here)
- `/system/priv-app/Launcher3/Launcher3.apk`

A **bounded sweep** (dump → scan `classes*.dex` with Python `zipfile` → delete, one APK at
a time) was run over the SDK marker and an impl-named class `CarInstrumentServiceImpl`
across: DiCarServer, ClusterDebug, AmapService, MediaController, MediaControllerWidget,
Cota, Launcher3, CustomServer, AppServer, MdconManager, CarSettingsPlugins, CarSetting,
CarStatusProvider, AirConditioning, XCall, IntegrationMediaCenter, BydSmartTravel,
BydFLOAutoService, BydAutoTMap, and the framework jars `oem-services.jar`, `services.jar`,
`idd-idps-comm.jar`.
- Only **Cota, Launcher3, (and TelenavHere by offset)** carry the instrument SDK, and only
  as **client** pieces (`Stub`/`Proxy`/`Default`/`Manager`). **No `CarInstrumentServiceImpl`
  was found anywhere**, and `ICarInstrumentService` has **0 references in DiCarServer**
  (which hosts the SPI — see below) even though DiCarServer *does* implement the sibling
  `CarAdasServiceImpl`, `CarCabinServiceImpl`, `CarInfoServiceImpl`, `CarLocaleServiceImpl`,
  `DrivingStateServiceImpl`.
- Caveats: an impl inside a **compressed-dex** APK not in the scanned set would be invisible;
  and the `/product` and `/navi` partitions are **not in this image** (empty mount points).
  So this is "not found in DiCarServer or the ~19 components scanned", not a proof of
  universal absence — though architecturally (SPI is per-process, hosted by DiCarServer) an
  impl would have to live in or be loaded by DiCarServer, where it is absent.

## Methods — AIDL transactions of `ICarInstrumentService`

Descriptor: `com.byd.car.feature.instrument.ICarInstrumentService` (14 transactions).
Returns are BYD wrapper types `com.byd.car.Result` (read) / `com.byd.car.Status` (write).

| Txn | Method | Kind | Argument | Effect |
|----:|--------|------|----------|--------|
| 1 | `getInstrumentConfig(int featureMask)` | read | FeatureMask | read AUTO_BRIGHTNESS(1)/THEME(2)/MENU(4) config |
| 2 | `getMenuVersion()` | read | — | version (double) |
| 3 | `getThemeVersion()` | read | — | version (double) |
| 4 | `getSupportedThemes()` | read | — | list of theme ids |
| 5 | `getInstrumentTheme()` | read | — | current theme id |
| 7 | `getMenuType()` | read | — | menu layout id |
| 8 | `isMenuVisible()` | read | — | bool |
| 10 | `getBrightnessLevel()` | read | — | `com.byd.car.Brightness` |
| 12 | `getNavigationType()` | read | — | nav-mode id |
| 14 | `isSteeringWheelControlAdjustmentEnabled()` | read | — | bool |
| **6** | **`setInstrumentTheme(int theme)`** | **write** | theme id | switch cluster to a **built-in** theme |
| **9** | **`setMenuVisible(boolean visible)`** | **write** | bool | show/hide cluster menu |
| **11** | **`setBrightnessLevel(int level)`** | **write** | int | cluster brightness |
| **13** | **`setNavigationType(int type)`** | **write** | nav-mode id | nav display mode |

### What the writers can actually select (enum ranges — config, not content)
- `InstrumentTheme`: `DRIVING(1)`, `MAP(2)`, `SIMPLE(3)`, `NIGHT_VISION(4)` — one of 4 pre-built themes.
- `NavigationType`: `OFF(-1)`, `SIMPLE(1)`, `FULL_SCREEN(2)`.
- `MenuType` (read-only): `LEFT_SINGLE_RIGHT_DOUBLE(1)`, `LEFT_DOUBLE_RIGHT_DOUBLE(2)`.
- `setMenuVisible(bool)`, `setBrightnessLevel(int)`.

No string/byte[]/Bitmap/Parcelable-view parameter exists anywhere in the interface. The
`event/InstrumentEventIds` are only *change notifications* for these same fields
(THEME_CHANGED, BRIGHTNESS_CHANGED, NAVIGATION_TYPE_CHANGED, MENU_* …).

## Reachability / registration / permission

**Not a ServiceManager-named binder.** You cannot `service call <name> …` from a shell.
Access is through BYD's **SPI** (Service Provider Interface) framework:

1. Client calls `Spi.getService(context, ICarInstrumentService.class)`.
2. `RemoteServiceManager.queryRemoteBinder()` does
   `resolver.query(contentUri, null, null, new String[]{serviceClassName}, null)` and
   reads the `IBinder` out of the returned `BinderCursor`. `contentUri` is injected at SPI
   init via `IpcConfig.Builder.setContentUri(...)`. **Confirmed (not assumed):** Cota's
   `classes.dex` contains the literal
   `content://com.byd.car.server.provider.CarServiceProvider/sync_binder` right next to
   `setContentUri` — so the instrument client resolves through **DiCarServer's**
   `CarServiceProvider` (which `extends BinderProvider`, `android:exported="true"`).
   Server side, `BinderProvider.query()` runs
   `Spi.getService(context, Class.forName(selectionArgs[0]))`.
3. The caller wraps the returned binder with `ICarInstrumentService.Stub.asInterface(binder)`.

**On THIS build the pointer should fail.** `Class.forName("com.byd.car.feature.instrument.ICarInstrumentService")`
runs in the DiCarServer process; that interface is app-bundled (no BYD framework jar on the
boot classpath carries it) and DiCarServer has 0 copies of it, so `Class.forName` throws,
is caught, and `query()` returns null → no binder. A working call needs a build where
DiCarServer actually hosts an instrument module.

**Host process:** DiCarServer — manifest `package="com.byd.car.server"`,
`sharedUserId="android.uid.system"`, `android:persistent="true"`. The SPI provider's
`onCreate()` registers modules (`IModuleInitializer`); in this image the registered
`com.byd.car.feature` services are carinfo/cabin/locale/adas/driving/property — **no
instrument module**, and `DiCarService` explicitly pre-inits only
`ICarInfoService`/`ICarCabinService`/`ICarLocaleService`.

**Permission:**
- The handoff provider `com.byd.car.server.provider.CarServiceProvider` is
  `android:exported="true"` with **no `android:permission`/`readPermission`** attribute,
  and `BinderProvider.query()`/`CarServiceProvider` contain **no** `checkCallingPermission`
  / `enforce…` / UID check in code. So at the *provider* gate the binder looks obtainable
  even by a normal app (UNCONFIRMED). (The only permission DiCarServer *declares* is a
  `normal`-level `com.byd.car.server.PROVIDER`, not applied to this provider element.)
- Real enforcement, if any, must live inside the **service Impl** — which is **not found
  in this image**, so it is **unknown**. Evidence from the sibling that *is* present:
  `CarInfoServiceImpl` has no in-code permission check and delegates through
  `com.byd.car.property.ICarPropertyService` / `CarPropertyValue` and the
  `com.byd.datasource` + `com.byd.feature.*` layer — i.e. the existing DiCarServer
  property/datasource path that fronts the MCU. By analogy the instrument write path would
  reuse that same layer, where the `BYDAUTO_*_{GET,SET}` (signature/privileged) permission
  wall and system-UID gating that READ_MECHANICS documents actually apply — but this is
  **inferred from the sibling, not observed for the instrument impl**.

## Comparison to `BYDAutoInstrumentDevice`

| | `BYDAutoInstrumentDevice` (known) | `ICarInstrumentService` (this) |
|---|---|---|
| API style | `BYDAutoXDevice` reflection + `0x…` channel IDs | modern AIDL via SPI ContentProvider handoff |
| Content it *exposes IDs for* | call timer (**proven on car: renders**), music/singer, lyrics, next-road-name, ACC/lane widgets (**untested or did not render — see PLAN.md: custom text & turn arrows did NOT show**) | **none** — only theme/brightness/menu/nav-mode selection |
| Transport | DiCarServer → `BYDAuto*Device`/datasource → MCU/CAN | DiCarServer SPI → (impl not found here) → same property/datasource/MCU layer (sibling evidence) |
| Permission wall | BYDAUTO_INSTRUMENT_* (bypassed via ContextWrapper) | provider gate open; write path inferred same property/MCU layer (unconfirmed for instrument) |

**Same path, not a new transport.** The overlap is concrete: the brightness / menu / nav
controls `ICarInstrumentService` offers already exist as IDs in `BYDAutoInstrumentDevice`
(`INSTRUMENT_BACKLIGHT_BRIGHTNESS`/`_MODE_*`, `MENU_STATE_*`, `NAVI_*`) and in
`Instrument.java` (`INSTRUMENT_BACKLIGHT_BRIGHTNESS_SET = "0x3E300018"`, backlight-auto-mode
set IDs, etc.). So it is a thinner, higher-level **config façade** over the same MCU path.
For custom text/graphics it is a regression, not an opening. (This "can't inject content"
cap is read off the **Feb 2026** interface; the car's **May 2026** build could in principle
add transactions — unverified.)

## Concrete pointers (if ever tested on-car — content-injection not expected)
- Provider to query for the binder: `content://com.byd.car.server.provider.CarServiceProvider/sync_binder`, `selectionArgs = ["com.byd.car.feature.instrument.ICarInstrumentService"]` (on **this** Feb build expect **null** back — no impl; try on the car's May build).
- Transaction map above (set theme=6, menuVisible=9, brightness=11, navType=13).
- The only observable cluster effects to expect: theme swap (DRIVING/MAP/SIMPLE/NIGHT_VISION), nav-mode toggle, menu show/hide, brightness.

## What stays unknown
- Whether the car's **May 2026** build hosts an actual `ICarInstrumentService` impl (this
  Feb 2026 image does not). Even if it does, the interface shape above caps what it can do.
- The real permission/UID check (lives in the absent impl).
- Whether `setInstrumentTheme`/`setNavigationType` even take effect on a single_os=1 cluster,
  or are no-ops/guarded.
- Exact `Result`/`Status`/`Brightness` payload fields (not needed for the verdict).

## Reproduce
```
D=debugfs
IMG=(local analysis dir)/fw/system.img
rg -a -b -o "ICarInstrumentService" "$IMG"          # offsets (NO timeout wrapper)
# offset/4096 -> block; $D -R "icheck <block>" ; $D -R "ncheck <inode>"
$D -R "dump /system/priv-app/Cota/Cota.apk <out>/Cota.apk" "$IMG"
unzip -o Cota.apk 'classes*.dex' -d dex_Cota
jadx --single-class com.byd.car.feature.instrument.ICarInstrumentService \
     --single-class-output out.java dex_Cota/classes.dex
```
Dumped artifacts (scratchpad, non-durable):
`(local analysis dir)/icar/` (Cota.apk, DiCarServer.apk,
dex_*, out_*.java, s_*.java, DiCar_dec/AndroidManifest.xml).
