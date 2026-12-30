# Prior Art: Custom Content on the BYD Instrument Cluster (e-platform 3.0 / DiLink 3 family)

> **CAVEAT — these are unverified third-party claims.** Everything below comes from public GitHub
> repos (docs/code/issues), Telegram changelogs, a commercial product's own pages, and blogs. None
> was reproduced by us. READMEs, product pages and issue text are the authors' own words; marketing
> copy overstates (see Yoldaş). Where a source names the exact car/software it tested on, that is
> noted. Treat each as a lead, not fact. Researched 2026-12-29.

---

## Verdict (split by the variable that actually decides it)

The deciding variable is **NOT the DiLink number** (3/4/5). It is whether the cluster compositor is
reachable from Android: whether **`AutoContainerNative`** is registered (BYDMate also keys off
`ro.build.system.fission_single_os`). "DiLink 3" contains two worlds: single-OS (our Dolphin:
`fission_single_os=1`, Qt cluster in its own container, independent of infotainment — `AutoContainer`
is a stub) and non-single-OS (Han EV 2023 is the one with a *documented* `fission_single_os=0`;
`AutoContainer` hands out a cluster VirtualDisplay there).

**1. Custom free text / image / skin *drawn* onto the cluster (arbitrary surface)**
- **Single-OS Dolphin/Atto: no working public example; the known route is blocked.** The projection
  route needs the `AutoContainer` VirtualDisplay, which is a stub on single-OS. Corroborated for the
  Dolphin specifically by **BYDMate issue #532** ("Dolphin 2023, DiLink 3.0: no cluster display
  screen, amapservice hints not shown") and by wheregoes. Even Yoldaş (a free pilot app that sells
  AI-designed cluster skins) states it cannot project to the cluster where "the cluster runs
  independently of the infotainment system" and "cannot project to the instrument cluster on any
  ATTO 3 in Türkiye" (its wording; "independent cluster = single-OS" is our inference).
- **Non-single-OS (e.g. Han; Yoldaş's dev car is a Seal): possible.** Yoldaş *claims* user-designed
  skins + "make room for a photo of your own" (no confirmed model named on the page — **claimed**);
  BYDMate projects a nav app onto the Han cluster VD (**confirmed on car**). So arbitrary cluster
  content exists in the wild — just not on single-OS.

**2. Custom TEXT fed into a built-in cluster field — OPEN on single-OS, our top untested lead**
- This is NOT just the call/nav fields. There is a **music/"now-playing" card** and a **three-line
  lyrics** field on the cluster, written via `BYDAutoInstrumentDevice` methods through the
  **`autoservice` binder (no AutoContainer needed)**. Multiple projects write *custom* text into
  them: DiPlay's "Dashboard song" (`INSTRUMENT_MUSIC_INFO_SET`, title ≤255 B UTF-16LE, source=11
  "others") with cluster album-art confirmed on a **Song Pro (#1033)**; a MicroG YT-Music/Spotify
  patch writes the title (≤246 B UTF-16LE) on a **Destroyer**; `feeluown/FuoEvolve` publishes lyrics
  via `sendThreeLineLyrics`. These are genuine "custom text in a built-in field" precedents — but on
  cars where the cluster card renders, **none confirmed on a single-OS Dolphin.**
- On our Dolphin: the **call** field renders numbers (timer) but not the name (we tested
  `INSTRUMENT_CALL_INFO_SET`/`sendCallInfo` in UTF-16LE — no text); the **music/lyrics/next-road**
  fields (`0x43FB1008`, `0x1F2A1008`, `0x43FA1008`) are planned in `cluster-text-channels.md` but
  have **no recorded results**. Because the music/lyrics path uses `autoservice` and not
  `AutoContainer`, it is worth testing even on single-OS, with the readback methods
  (`getMusicInfoResult`, `getRoadNameCheckState`) to tell "rejected" from "accepted-but-not-shown."

**3. Map / turn-by-turn / camera on the cluster**
- **CONFIRMED by others — only via projection, only on non-single-OS.** DiPlay (map/guidance on Han
  DiLink 3; CarPlay map on DL5), BYDMate (nav on Han), Overdrive (camera), DashCast — all use the
  `AutoContainer` VirtualDisplay and bail where it is absent. On single-OS it is the proven
  dead-end (our arrow test parsed the data but logged "send to independent CAN" with nothing on the
  cluster; BYDMate #532 reports the same on a Dolphin).

**Bottom line for the single-OS Dolphin:** arbitrary drawing/projection on the cluster — no working
example found and the known route is blocked. Text in built-in fields — the **music/lyrics card is
an open, untested lead that does not need `AutoContainer`**; call-timer numbers confirmed, caller
name and all direct text channels unproven. Map/app/skin projection needs the `AutoContainer` VD
(stub on single-OS). The only correction to our framing: don't say "DiLink 3 can't do cluster
projection" in general (it can, on non-single-OS DiLink 3), and don't treat built-in-field text as
fully closed — the music/lyrics channel is untested.

---

## Findings table (tags: confirmed working / claimed / center-screen-only / dual-OS-only / failed)

| Source | Model / OS variant | What reached the cluster | Method | Tag |
|---|---|---|---|---|
| wheregoes/byd-dolphin-hacking | Dolphin, DiLink 3, single-OS (`fission_single_os=1`) | theme/skin/day-night all blocked | AutoContainer stub | **failed** (our ceiling) |
| BYDMate issue #532 | Dolphin 2023, DiLink 3.0 | no cluster display; amapservice hints not shown | — | **failed** (Dolphin-specific) |
| Yoldaş product pages | Atto 3 / cluster-independent 13.1.32+ | "cannot project" (stated) | — | **failed / not supported (vendor admission)** |
| Yoldaş | Seal (dev car) / non-single-OS | map + AI-designed skin + own photo | project Android surface to cluster VD | claimed (no confirmed model named) |
| AndyShaman/BYDMate | Han EV 2023, DiLink 3, `fission_single_os=0` | nav app on cluster | `AutoContainer 16→35` → `fission_bg_xdjaVirtualSurface`, `am start --display` | **confirmed working** (non-single-OS) |
| shihabal3amri/DiPlay | Han EV (GCC) DiLink 3; DL5.0 | turn arrow + road + ETA (built-in AMap fields); CarPlay map; cluster song/album-art (Song Pro) | AMap broadcast + `AutoContainer 39`; CarPlay projection; `INSTRUMENT_MUSIC_INFO_SET` via autoservice | **confirmed working** (non-single-OS / DL5) |
| morphe ytmusic-spotify (Destroyer) / FuoEvolve | BYD Destroyer / unspecified | custom song title / 3-line lyrics in cluster card | `INSTRUMENT_MUSIC_INFO_SET` / `sendThreeLineLyrics` via autoservice | claimed (built-in field, custom text) |
| DiPlay call path | DiLink 3 (Han) | call state/name/time → device 1007 | `autoservice` binder via adb | claimed (name render unconfirmed anywhere) |
| yash-srivastava/Overdrive-release | BYD (sentry) | sentry camera to cluster | `fission` PRESENTATION VD; UNAVAILABLE if no native | claimed, gated on AutoContainerNative |
| Kiroha/byd-dashcast | Seal EU DiLink 3 (per BYDMate's citation); DL5 | cluster projection (dashcam) | AutoContainerNative VD; `getAutoCarDisplay` read-only probe "never run on a car" | claimed |
| fangkampanat/google-maps-automotive-patches | BYD head units, DiLink 3 | GMaps on **center screen**; optional cluster turn card | MicroG app; cluster "made for Sealion 7, not tested on a car" | **center-screen-only** |
| OpenBYD (Telegram) | not stated | projected apps on cluster; "HUD directions" | projection | claimed (model/OS not stated) |

---

## The decisive technical consensus (projection route, same wall)

DiLink-3 cluster *projection* everywhere uses the same sequence:
`service call AutoContainer 2 i32 1000 i32 16` → wait ~3 s → `… 35` →
`AutoDisplayService.createVirtualDisplay()` creates **`fission_bg_xdjaVirtualSurface`** (1920×720 or
1280×480, `FLAG_PRESENTATION`, owner `com.xdja.containerservice`), then
`am start --display <id> --windowingMode 5 <pkg>`; undo `… 18` then `… 0`.

Who documents the gate:
- **BYDMate** `docs/dilink3-cluster-activation.md`: daemon "sends nothing unless Android 10;
  `AutoContainerNative` is registered; `fission_single_os` is not 1. Every other firmware gets the
  answer **UNSUPPORTED**." On-car confirm: **Han EV 2023, `fission_single_os=0`**. (BYDMate is the
  only project shown keying on `fission_single_os`; the others key on `AutoContainerNative`.)
- **wheregoes/byd-dolphin-hacking**: single-OS Dolphin → "AutoContainer service is a stub — no
  AutoContainerNative"; `BYDAutoInstrumentDevice` permission-blocked for shell UID 2000.
- **Overdrive** `ClusterProjectionController.java`: `UNAVAILABLE`/`NATIVE_UNAVAILABLE` verdicts when
  no AutoContainer endpoint/native backend.
- **DashCast** `docs/CLUSTER_DL5_PROJECTION_HANDOFF.md`: "AutoContainer Java service checks
  `ServiceManager.checkService("AutoContainerNative")`; null ⇒ no cluster VirtualDisplay." Its
  `FissionHostSvc.getAutoCarDisplay` (txn 101, DL3) is a **read-only** getter over the same registry
  the compositor reads, returns −1/−1 until a projection populates it, and is "never run on a car" →
  **not** a route around AutoContainer.
- **Yoldaş** (product): "Projection isn't possible on software 13.1.32 and later if the cluster runs
  independently of the infotainment system"; "cannot project to the instrument cluster on any ATTO 3
  in Türkiye." (Its README blanket-lists "DiLink 3 → cluster display: Yes" with Dolphin/Atto 3 among
  supported models; the detailed pages walk it back along the single-OS line. Dev car = Seal.)

---

## Repo-by-repo (every named repo exists — none fabricated)

- **`AndyShaman/BYDMate`** <https://github.com/AndyShaman/BYDMate> — Russian app; cluster nav via the
  VD. Gated on non-single-OS; on-car confirm is the Han; README cluster screenshots are Sealion 07.
  **Issue #532 shows it fails on a DiLink-3 Dolphin** ("no cluster display"). Also has
  `ClusterMusicFids`/`ClusterMusicCard` (the stock `com.byd.mediacontroller` fills the cluster music
  card via `INSTRUMENT_MUSIC_INFO_SET`) and HUD `sendNextPathName` channels. **[confirmed on
  non-single-OS; failed on single-OS Dolphin #532]**
- **`KokoMoko/Kom-BYDMate`** <https://github.com/KokoMoko/Kom-BYDMate> — BYDMate fork; same channels
  (`KomCanMusic`, FID 1140527112). **[fork]**
- **`shihabal3amri/DiPlay`** <https://github.com/shihabal3amri/DiPlay> — CarPlay receiver. DiLink-3
  cluster guidance/map basis = **BYD Han EV (GCC)**; CarPlay cluster map validated on **DL5.0**;
  "Dashboard song" writes `INSTRUMENT_MUSIC_INFO_SET` via autoservice (cluster album-art confirmed on
  a **Song Pro #1033**). Caller name via device 1007 mirrors stock, render unconfirmed. Many forks
  (`DiPlay-Leapmotor`, `CarPlay-for-Android`, `DiPlay-CN`, `ZeePlay`, …). **[confirmed non-single-OS /
  DL5]**
- **`wheregoes/byd-dolphin-hacking`** <https://github.com/wheregoes/byd-dolphin-hacking> — single-OS
  Dolphin; our ceiling's twin; lists `sendThreeLineLyrics` etc. as existing-but-unverified.
  **[failed on single-OS = our ceiling]**
- **`yash-srivastava/Overdrive-release`** <https://github.com/yash-srivastava/Overdrive-release> —
  sentry camera to cluster VD; same gate; ships `BYDAutoInstrumentDevice` stubs. **[claimed, gated]**
- **`yoldas-io/yoldas`** <https://github.com/yoldas-io/yoldas> + <https://yoldas.io/en/cluster-display>
  — free pilot; sells AI-designed cluster skins + own photo + map-on-cluster + community clusters.
  Confirmed model: none named (dev car Seal). Own pages: cannot do it on single-OS 13.1.32+/Atto 3.
  **[skins claimed on non-single-OS; explicitly fails on single-OS Dolphin/Atto]**
- **`fangkampanat/google-maps-automotive-patches`**
  <https://github.com/fangkampanat/google-maps-automotive-patches> — GMaps Automotive (via MicroG) on
  the **center screen**; optional cluster turn card "Made for the Sealion 7, not tested on a car yet."
  **[center-screen-only]**
- **`luizfasiqueira/byd-car-sdk`** — BYD HAL SDK stubs incl. `BYDAutoInstrumentDevice`. **[stubs]**
- **`angoikon/byd-trip-stats`** — trip stats/data-viz, center screen. **[data app]**
- **`samuelvoltarius/panoptes`**, **`hinzwifi/electro-byd-ha`** — community app / HA integration.
  **[not cluster content]**
- Also surfaced writing the same instrument text FIDs: `wayyoungboy/open-byd-display`,
  `sunlixWhyNotAvailable/byd-turnsignal-cameraview`, `rushiforai/morphe-archive` (YT-Music/Spotify
  for Destroyer), `feeluown/FuoEvolve` (lyrics), plus decompiled-stub repos (`adricl/...`,
  `rewin0087/...`, `tonysmith1sme/...`, `engancha2/...`, `andrewloable/...`,
  `leminhtran8668/BydLauncherMap`).

## Issues / forums
- **Issues (most direct evidence):** BYDMate **#532** (Dolphin DiLink 3 — no cluster, amapservice
  hints not shown) and **#424** (blind-spot cam in cluster resets the right display module) are the
  clearest Dolphin/cluster reports; DiPlay **#497** ("Unable to project map on dashboard, Song
  Champion 2023 DL4"), **#1110** (dashboard/HUD). Yoldaş issues are mostly "add my model" requests.
  None describes custom text/image/skin working on a single-OS Dolphin/Atto cluster.
- **Forums:** not effectively covered — a few US-indexed web/Reddit queries only; no 4pda/XDA/Drive2/
  Chinese threads opened (US-only search did not surface BYDMate/Yoldaş community threads). Treat as
  "no evidence found," not a verified negative. Owner manuals document only built-in cluster themes.

---

## Leads that touch our ceiling

1. **TOP LEAD — the music/lyrics cluster card (no `AutoContainer` needed).** Others write custom text
   into `INSTRUMENT_MUSIC_INFO_SET` (title) and `INSTRUMENT_THREE_LINE_LYRICS_SET` (3 lines) through
   `autoservice`, and cluster album-art renders on a Song Pro. Our Dolphin has these planned but
   **never run**. Test them with a fake media context up, reading `getMusicInfoResult` /
   `getRoadNameCheckState` to separate "rejected" from "accepted-but-not-rendered." Also the
   OVERSEA next-path variant (`0x1F7A1008`) is distinct from the domestic one and not covered by the
   failed AMap arrow test.
2. **The arrow failure is not conclusively "AutoContainer."** Our `test.sh arrow` did NOT send the
   preformatted `SEG_REMAIN_DIS_AUTO`/`ROUTE_REMAIN_*_AUTO`/`ETA_TEXT` extras that DiPlay says the
   `com.example.amapservice` adapter needs; DiPlay also notes the CAN guidance registers parse only
   Chinese-format text; and there is a separate cluster-mode set, `INSTRUMENT_NAVI_TYPE_SET`
   (`0x4C10A018`) via `autoservice`, we did not try. Three untested differences before concluding the
   nav path is purely AutoContainer-gated.
3. **Caller name vs timer.** We used the exact opcode and encoding (UTF-16LE); name didn't render,
   timer did. An **outgoing** call was logged (`logs/20261229-165244-call.txt`) but what the cluster
   showed was not captured; a **saved-contact incoming** call (PLAN.md test 0) is the clean remaining
   test of whether the stock path renders the name.
4. **Single-OS is firmware-set.** Taking the Dolphin out of single-OS (so `AutoContainerNative`
   registers) is the only route to arbitrary app projection; firmware/root-level, consistent with our
   `cluster-feasibility` dead-end. Our Dolphin is confirmed `fission_single_os=1`.
5. **CAN "both OS modes" is not a contradiction** — reaching the MCU via `com.byd.cluster.spi` ≠
   rendering on the cluster; matches our `cluster-can-feasibility.md` (inject yes, aim no / MCU-gated).
