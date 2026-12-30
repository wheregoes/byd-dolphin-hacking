# BydThemeStore — can it deliver a non-root custom CLUSTER theme?

> **FIRMWARE-DERIVED, UNCONFIRMED ON THE CAR.** Everything below is decompiled from
> `BydThemeStore.apk` (pulled from `system.img`) plus the existing DiCarServer decompile
> (`jadxout/`). A string, class, constant or content URI proves only that it exists in this
> image — not that a call succeeds, that a provider is reachable, or that anything renders on
> the cluster. Every on-car item is a **suggestion to probe**, never something run here.
>
> **Image caveats:** this image is build **2602** (Feb 2026); the car in the on-car test log (see driver-display.md)
> runs **2605** (May 2026) — same branch, ~3 months newer, so IDs/gates could differ. `/product`
> and `/navi` are not in this image. `debugfs` = real ext4 listing; AOT-compiled framework
> classes (oat/vdex) were not decompiled.

## TL;DR verdict

**A non-root custom cluster theme via ThemeStore is NOT plausible on this (f50 / single-OS)
Dolphin. It is effectively IVI-only here, and signature-locked for any modification.**

Three independent walls, any one of which is fatal:

1. **Flavor gate (fatal in this APK).** The cluster-skin branch runs only when the app's
   compiled-in flavor equals `f100` **or** `lc`. This build's flavor is the literal string
   `"f50"` (`Common.FLAVOR_TYPE_50F = "f50"`). `"f50".equals("f100")` and `"f50".equals("lc")`
   are both false, so the cluster branch in `ApplyUtils` is **never reached**. Applying any
   theme on this build calls only `setThemeOrWallpaper(...)` → IVI.
2. **Single-OS gate (second wall, never even reached here).** Even on the `lc` flavor the
   branch additionally needs `isNotSingleCluster()` — which reads `ro.build.system.fission_single_os`
   and returns true only when it is `0`. This firmware is `fission_single_os=1`, so it would
   return false anyway. (`f100` skips this check, but this build is not `f100`.)
3. **No custom content, no sideload path.** Even when the cluster branch *does* run (on other
   flavors), it sends only a numeric **clusterId** (a selector for a pre-provisioned built-in
   skin) over the AutoContainer intercom. It never uploads graphics. And ThemeStore has **no
   INTERNET permission**, and **no download/unzip/install code in BYD's own code** — it cannot
   fetch or install a theme package. Modifying the app or its assets means re-signing with BYD's
   signing key (see Signature), which is not available.

Additional confirmation from app init: `MultipleThemeApplication.onCreate` initializes the
`ClusterApiManager` (`q.a.b(this)`) **only** when flavor is `f100` or (`lc` && `isNotSingleCluster`).
On this `f50` build it skips init and logs literally `"f50 is not cluster"`. So on this build the
cluster bridge object is **never even constructed**, not merely unused.

The cluster branch is **present but dead code** on this build. It is a *selector of built-in
cluster skins*, not a loader of custom cluster content.

## What a "theme" actually is here

Not a downloadable package. A theme is a **JSON entry + bundled image assets inside the system
APK itself**. `assets/res/theme/ivi/ivi.json` defines **6 built-in themes** (resId
`100000010`–`100000015`, Chinese names 默认主题 / 未来城市 / 宁静空间 / 星空 / 质感 / 漓). Each entry:

```json
{ "resId":100000010, "clusterId":120000001, "resType":"1", "childType":"2",
  "portCover":[...preview jpgs...], "landCover":[...],
  "wallpaper":["file:///android_asset/res/theme/100000010/wallpaper/wallpaper.jpg"],
  "wallpaper_night":[...], "wallpaper_land":[...], "wallpaper_land_night":[...] }
```

`AutoRes` (the bean) fields: `resId, resName, resType, childType, clusterId, cluster[],
cluster_preview_dm[], cluster_preview_ev[], fse[], wallpaper*/land/night[], portCover/landCover[]`.
ID ranges: theme resId `10000001x`; matching clusterId `12000000x`; **wallpaper id** =
`resId >= 110000010` (`Common.isWallpaperId`) — the carousel/user-added-wallpaper range.
`resType "1"` = theme, `"2"` = wallpaper. The bundled theme payload is **IVI wallpaper JPG/WEBP
only** — there are no cluster graphics in the APK; the cluster side is referenced solely by the
`clusterId` integer.

App label is `主题` ("Theme"), package `com.byd.automultipletheme`.

## The apply pipeline (and exactly where the cluster branch stops)

`ApplyUtils.applyMultipleTheme(AutoRes)` and `applyAccountTheme(...)`:

```
if (autoRes.clusterId != null
    && ( "f50".equals("f100")                                  // FLAVOR_TYPE_100F
         || ("f50".equals("lc") && isNotSingleCluster()) )) {  // FLAVOR_TYPE_LC + os==0
    //  ↑ ALWAYS FALSE ON THIS BUILD  → branch never taken
    BydClusterUtils.getInstance().isSetClusterSkinSuccess(clusterId)   // cluster skin
        → then setThemeOrWallpaper(...)                                // + IVI
} else {
    setThemeOrWallpaper(autoRes)                                       // IVI ONLY  ← this build
}
```

**IVI side (`setThemeOrWallpaper` → `AutoUtils` / `WallpaperUtils`)** — this is all that runs here:
- `resType == 2` (wallpaper): `AutoUtils.setWallpaper(AutoRes)`.
- Wallpaper is written through content provider **`content://com.byd.wallpaper/external`** via
  `ContentResolver.call(...)`: methods `set_wallpaper_path` (bundle keys `wallpaper_path`,
  `app_version_name`, `wallpaper_service`), `get_wallpaper_info` / `get_wallpapercenter_version`,
  `clear_wallpaper`, `set_wallpaper_loop_duration`. On the client side `set_wallpaper_path`
  accepts an arbitrary path string — **but this is the caller only; whether the `com.byd.wallpaper`
  provider restricts paths or callers is unknown** (that provider APK was not pulled). It is
  guarded by `com.byd.wallpaper.permission.WRITE_SETTINGS` (the permission's declared
  protectionLevel was not read here, so "signature/privileged" is unconfirmed).
- `resType != 2` (theme): on `f50` this build does `ICarPropertyManager.setProperty("byd_app_theme",
  resId)` — an **int car property**. On `f100` it instead writes `CarSettings.Global.putString(..,
  "byd_app_theme_res_info", <IFRseApplyResBean json>)` (the RSE / rear-seat variant).
  `byd_app_theme` is registered in DiCarServer's `CarSettingsMapping` merely as type `"int"`
  (storage, no cluster routing); the whole-image scan shows it is *read back* by IVI apps
  (`BydBootGuide`, `BydCpdWarn`, `BydFLOMusic`) that self-theme — **no handler was found that
  forwards it to a cluster-skin or instrument setter**.
- A multi-screen apply exists: `setOtherScreenTheme` → `ScreenUtils.applyRes(resId, resType,
  toDevice)` pushes a theme to *another IVI display/device* (`toDevice` index) — still IVI-family,
  not the cluster.

**Cluster side (`BydClusterUtils` → `q.a` = `ClusterApiManager`)** — dead on this build:
- `setClusterSkinResource(int resId)` → `((q.a.c) q.a.a()).a(String.valueOf(resId))`.
- `q.a.a(String)` builds a FlatBuffer (cmd field = 2 = SET_SKIN; a mode flag; the string) and
  sends it via **`AutoContainerManager.sendInfo2(8, bytes)`** — the AutoContainer **intercom
  channel** (`"[Cluster]-IntercomSdk"`). It waits 300 ms for a reply code. `9008` = `重复设置`
  ("already set") is treated as success; result `9011` → `THEME_SET_CLUSTER_MORE`; other non-zero
  → `THEME_SET_CLUSTER_FAIL (9001)`.
- Command/sub IDs defined: `CLUSTER_CMD_ID_QUERY=1`, `CLUSTER_CMD_ID_SET_SKIN=2`,
  `CLUSTER_CMD_ID_SET_CAR_SKIN=3`; `CLUSTER_SUB_ID_DEFAULT/QUERY/QUERY_CAR_INFO=0/1/2`.
- From the app's view this is **one `sendInfo2` onto the AutoContainer service** — not an `.rcc`
  swap and not a direct ECU write; **what happens past AutoContainer is unknown from this APK**.
  Per this project's prior finding (`SYSTEM_IMG.md`, memory `cluster-feasibility`), the
  **AutoContainer bridge is a decided dead end on `fission_single_os=1`**. So even if the flavor
  gate were passed, the transport is the known-dead one.
- This cluster intercom SDK (`q.a` = "[Cluster]-IntercomSdk") is **not unique to ThemeStore** — the
  whole-image scan finds `setClusterSkinResource` embedded also in `MediaController.apk` and
  `Cota.apk` (the OTA app). All route through the same AutoContainer channel.

### Path mode (the only "custom content" hint — and why it still dead-ends)
`q.a.a(String)` is **not strictly ID-only**. It rejects a string that contains `/` unless it
**ends with `/`** (`return -8` otherwise), and sets mode flag `i4 = (no "/") ? 1 : 0`. So the
protocol has a **bare-name/ID mode** (flag 1) and a **directory-path mode** (flag 0). ThemeStore
only ever calls it with `String.valueOf(resId)` — a bare integer, flag 1. The directory-path
mode is **never exercised by this app, and what the receiver does with a path is unknown** (it is
handled on the AutoContainer/cluster side, not in this APK). It is the closest thing to "point the
cluster at custom content" found anywhere, but it is (a) unreachable from ThemeStore on f50,
(b) carried over the dead AutoContainer transport, and (c) of unknown, unverified receiver
behavior.

## Is the cluster touched at all on single-OS? Does byd_app_theme reach the instrument?

**No evidence that it does.** `byd_app_theme` / `byd_app_theme_res_info` are CarSettings globals
(`CarSettingsGlobal.BYD_APP_THEME`). In the DiCarServer decompile they surface in
`SystemSettingHandler` (`classic_byd_app_theme_had` visibility flag) and `CarSettingsMapping`
(where `BYD_APP_THEME` is registered simply as a `"int"` type) — i.e. a stored int setting. The
whole-image scan shows `byd_app_theme` is *read* by IVI apps (`BydBootGuide`, `BydCpdWarn`,
`BydFLOMusic`) that theme themselves. **No handler was found that routes `byd_app_theme` to a
cluster-skin or instrument-theme setter.**

The `setInstrumentTheme` / `InstrumentTheme` symbols in the image are a *separate* subsystem:
`setInstrumentTheme` appears in `TelenavHere.apk` (navigation), `Launcher3.apk`, and `Cota.apk`
(OTA); in DiCarServer, `com.byd.vem.MapUiManager.setDefaultInstrumentTheme` builds
`InstrumentClusterSettings` for the **maps/navigation instrument render** (its neighbouring calls
are `setGoogleRequirements()` / `updateMapsSettingsProto()`, i.e. the Maps/nav styling path, not
the wallpaper theme). It is **not wired to `byd_app_theme` or to the wallpaper theme store**. So
applying a ThemeStore theme on this single-OS build does **not** appear to touch the cluster: it
sets IVI wallpaper + the `byd_app_theme` int property only.

## Theme-manager service / `com.byd.bydcluster` — what was and wasn't found

- **`BydThemeManagerService` was NOT found.** A full byte-string scan of the entire 4.7 GB
  `system.img` (regex `BydThemeManager\w*|ThemeManagerService`) returns **zero hits** — the name
  does not occur anywhere in the image, including inside stored/uncompressed strings. (Caveat:
  the scan cannot see strings inside *compressed* dex/resources; but ThemeStore binds to no such
  service, and no app references it.) Theme logic lives entirely inside the `BydThemeStore` app
  (`com.byd.automultipletheme`). There is no separate "theme manager" system service in this image.
- **`com.byd.bydcluster`** (with `BydClusterActivity`, `com.byd.cluster.spi`, `libBydCluster.so` —
  the 29.5 MB Qt engine) is the **cluster-side** app per prior docs (`SYSTEM_IMG.md`,
  `cluster-debug-app.md`, `cluster-can-feasibility.md`). The scan finds the `com.byd.bydcluster` string in
  `BydDevelopmentTools.apk` (dev tooling), not in ThemeStore. ThemeStore does not call it directly;
  the only bridge toward the cluster is the AutoContainer intercom described above.
- **`cluster_theme1` / `cluster_theme2`** strings resolve (via `icheck`/`ncheck`) to
  `/system/lib64` — including `libBydDataSource.so`. The `.rcc` theme files are referenced by
  **native libs in `/system/lib64`** (the Qt cluster render side), i.e. the root/`/system`-only
  path already flagged off-limits. Nothing in ThemeStore names or touches the `.rcc` files.
- The account path (`com.byd.themeaccount.*`, `AccountChangeReceiver/Service`, provider
  `com.byd.themeaccount.ContentProvider`) ties into the DiLink account and re-applies a theme on
  account change (`applyAccountTheme` takes an `accountThemeRes` carrying a `resId`/`clusterId`).
  The account classes themselves were not read in full; but `applyAccountTheme` funnels into the
  same flavor-gated `BydClusterUtils` / `setThemeOrWallpaper` logic, so the inference is it carries
  a **theme ID**, not custom graphics. (Labelled as inferred.)

## Signature / verification walls

- **No INTERNET permission, no `REQUEST_INSTALL_PACKAGES`, no `sharedUserId`** in the manifest,
  and **no download/HTTP/unzip/install code in BYD's own code**. The "ThemeStore" is a **local
  theme picker over bundled assets**, not a downloader/installer. (Generic http classes under
  `j/` and Lottie exist as third-party library baggage, but are unusable without the INTERNET
  permission the app does not hold.)
- **BYD-signed.** `BydThemeStore.apk` is signed with a BYD cert:
  `Owner: EMAILADDRESS=auto_api@byd.com, O=比亚迪汽车工业有限公司, OU=RD, CN=auto_api`,
  `Issuer: CN=BYDAUTO-Co.Ltd-H-DCA` (SHA-256 `EF:E3:CA:8A:...:3E:FC`). (This cert was **not**
  compared against `framework-res.apk`, so whether it is *the* platform signing cert is not
  confirmed here — but it is a vendor/BYD key not available to a user.) The wallpaper permissions
  it uses (`com.byd.wallpaper.permission.WRITE_SETTINGS/READ_SETTINGS/RECEIVE_WALLPAPER_BROADCASTS`)
  have unknown protectionLevel (their declarations were not read). Replacing the APK or editing its
  assets to inject custom content requires **re-signing with a matching BYD key** (unavailable)
  **and** write access to `/system` (root). That is the signature lock.
- Exposed components (could be probed, see below): exported provider
  `com.byd.automultipletheme.ContentProvider` (`AutoContentProvider`) is guarded by
  `com.byd.automultipletheme.Permission.read/.write` — these custom permissions declare **no
  `protectionLevel`**, so they default to `normal` (any app can hold them). The provider backs
  carousel/wallpaper DB data only. Exported receiver `ChangeReceiver` listens for
  `android.intent.action.using_wallpaper_result`.

## On-car probes a future test COULD run (NOT run here — suggestions only)

Against the IVI (reachable) surface:
- `content://com.byd.wallpaper/external` — `ContentResolver.call("set_wallpaper_path", bundle{
  wallpaper_path=<custom jpg>})`; also `get_wallpaper_info`, `get_wallpapercenter_version`. Tests
  whether a custom IVI wallpaper can be set by path without the ThemeStore UI.
- CarSettings global `byd_app_theme_res_info` and car property `byd_app_theme` — read to confirm
  what the current theme id is and whether writing it changes anything on the cluster.

Against the cluster (expected dead on single-OS):
- The AutoContainer intercom `sendInfo2(8, <flatbuffer>)` with cmd `SET_SKIN(2)` — but this is the
  AutoContainer bridge already proven dead on `fission_single_os=1`; low value.
- `com.byd.bydcluster` / `BydClusterActivity` reachability (cluster-side) — separate line of work,
  not driven by ThemeStore.

## Where the pipeline stops for the cluster — one line

ThemeStore → (flavor is `f50`, not `f100`/`lc`; `ClusterApiManager` never even inits) → cluster
branch skipped → IVI-only (`com.byd.wallpaper` provider + `byd_app_theme` int property). The cluster
path that *exists* (`setClusterSkinResource` → `AutoContainerManager.sendInfo2`) only ever selects a
**built-in** skin by numeric `clusterId`, runs over the **dead AutoContainer** transport, and is
**dead code on this build**.

## Verdict, scoped

- **ThemeStore (the question asked):** gives **no** non-root custom cluster theme on this
  f50/single-OS image. Flavor-gated, single-OS-gated, built-in-ID-selector only, no download/install,
  and signature-locked for any modification. On this build it is effectively an IVI wallpaper picker.
- **A dedicated theme-manager service:** **not present** in this image (zero hits for
  `BydThemeManager*`/`ThemeManagerService` in a full-image string scan; files searched: the whole
  `system.img` byte scan, `BydThemeStore.apk`, the DiCarServer decompile in `jadxout/`, `oem-services.jar`).
- **The `.rcc` cluster-theme loader:** lives in native `/system/lib64` libs (`libBydDataSource.so`
  / `libBydCluster.so`), reachable only with root/`/system` write — unchanged dead end. No sanctioned
  app-level path reaches it.

**One nuance to keep separate:** the cluster command protocol (`q.a.a(String)`) *does* have an
unused **directory-path mode** (string ending in `/`, mode flag 0). That is the only file/path-based
cluster hook found anywhere — but it is unreachable from ThemeStore on f50, carried over the dead
AutoContainer transport, and its receiver-side behaviour is entirely unknown. It is not a usable
non-root path as things stand, but it is the single thread worth noting for any future cluster-side work.
