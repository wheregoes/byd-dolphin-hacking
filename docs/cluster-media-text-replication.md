# Cluster content via `BYDAutoInstrumentDevice` — replication spec from working OSS projects

> **THIRD-PARTY, UNVERIFIED ON OUR CAR.** Everything below is extracted from other
> people's open-source projects (source links at the end). Each sequence was confirmed by
> *its own authors* on *their* models/firmware, never on our Dolphin (fw
> 13.1.32.2605010.1, `fission_single_os=1`, CANFD, running `com.example.amapservice`). On
> our car only the call page is tested so far: custom NUMBERS render (`sendCallTime`
> timer), custom call TEXT does not, and Round 2 (music / lyrics / road) has **not** been
> run (the on-car test log (see driver-display.md), `cluster-channel-inventory.md`). Treat every sequence as a lead to
> test, not a fact. A return code of `0` is **not** proof of display (see the firmware
> caveat under Music).

## TL;DR — corrections to our assumptions

1. **Album art does NOT go through `BYDAutoInstrumentDevice`.** The only cluster-album-art
   path found (BYDMate) uses the **AutoContainer** binder (`sendInfo(2000, 0, <png path>)`),
   not the instrument device. The task's premise ("album art via the instrument device, NO
   AutoContainer") does not hold. DiPlay's "cluster album art" is different again: it draws
   its *own* pixels onto a cluster **Presentation display** (projection), not a BYD image
   channel. No image/bitmap feature appears on `BYDAutoInstrumentDevice` in any project here
   or in our own `cluster-channel-inventory.md` dump.
2. **Album art needs AutoContainer, which our own dig concludes is dead on this single-OS
   Dolphin** (`cluster-can-feasibility.md`, `cluster-channel-inventory.md`: "AutoContainer picture/map bridge
   is dead", `no AutoContainerNative`; corroborated by `wheregoes/byd-dolphin-hacking` on
   another Dolphin). The direct `sendInfo(2000,…)` cover write has not itself been run on
   our car, but the bridge it rides is reported dead. → Album art is **very likely a dead
   end on our model**.
3. **The high-level `sendMusicName()/sendMusicSource()/…` methods our tool uses may be
   no-ops on recent firmware.** The Destroyer patch reports that on fw `13.1.32.2608010.1`
   these wrappers first check `MediaStateDelegate.isFocusOwner()` (returns false) and return
   `0` without drawing. Our car is the *older* `…2605010.1`, so this is **plausible but
   unproven here** (no local decompile confirms `isFocusOwner` on our build). Either way,
   the projects that render switched to the **generic feature-id writes**. That — not a `0`
   return — is the lesson.

---

## Common mechanism (all projects agree)

**One device, generic writes, feature IDs resolved by name per firmware.**

- Device class `android.hardware.bydauto.instrument.BYDAutoInstrumentDevice`, device code
  `INSTRUMENT = 1007` (also `AUDIO = 1002`, `SETTING = 1023`).
- Build it: `getInstance(Context)`; if it throws (caller-side permission check), fall back to
  the private `BYDAutoInstrumentDevice(Context)` constructor via reflection
  (`setAccessible(true)`). All projects pass a **permission-faking `ContextWrapper`** whose
  `checkPermission`/`checkCallingPermission` returns granted for `BYDAUTO_INSTRUMENT_*`
  (Destroyer's `Allowed`, FuoEvolve's `BydPermissionContext`) — identical in spirit to our
  `CarContext`. DiPlay/BYDMate instead run under the **adb-shell uid** via `app_process`,
  because the app uid is refused the signature-level write while the shell uid is not.
- **Generic write entry points** (the ones that render; present on the car via
  `AbsBYDAutoDevice`, even though the thin public SDK stub omits them):
  - `int setMediaState(int dev, int fid, int value)` and
    `int setMediaInfo(int dev, int fid, byte[] value)` — used by DiPlay, BYDMate, Kom-BYDMate.
  - `int set(int[] fids, BYDAutoEventValue value)` — used by Destroyer and DiPlay factory-nav;
    build `BYDAutoEventValue()` and set field **`intValue`** (int) or **`bufferDataValue`**
    (byte[]); DiPlay's factory-nav uses **`intArrayValue`** for a batch. (Our
    `cluster-text-channels.md` also lists `postEvent(int,int,byte[],Object)` as an alternative.)
  - Reads: `service call autoservice 5 i32 <dev> i32 <fid>` (txn 5 = GET_INT).
  - Return `0` = accepted; DiPlay also accepts vendor code **`-2147482648`** (seen on a
    DiLink-4 Seal).
- **Feature IDs differ between CAN and CAN-FD**, so every project resolves them *by name*
  from `BYDAutoFeatureIds$Instrument` / `$Audio` at runtime and skips any missing symbol.

### Feature-ID reference (name → values seen; cross-checked with our local docs)

| Symbol (`$Instrument` unless noted) | Hex | Decimal | Carries |
|---|---|---|---|
| `INSTRUMENT_MUSIC_SOURCE_SET` (CAN-FD) | `0x33F00030` | 871366704 | int source enum |
| `INSTRUMENT_MUSIC_SOURCE_SET_OLD` (DiLink-3/4) | `0x43E00030` | 1138753584 | int source enum |
| `INSTRUMENT_MUSIC_INFO_SET` | `0x43FB1008` | 1140527112 | **byte[]** title, UTF-16LE |
| `INSTRUMENT_MUSIC_STATE_SET` | `0x43E0000A` | 1138753546 | int 1 play / 2 pause / 3 stop |
| `INSTRUMENT_MUSIC_PLAYBACK_PROGRESS_SET` | `0x43E00010` | 1138753552 | int 0–100 |
| `INSTRUMENT_RADIO_STATE_SET` | `0x43E0000E` | — | int (Destroyer sets 2 alongside music) |
| `INSTRUMENT_THREE_LINE_LYRICS_SET` | `0x1F2A1008` | 522850312 | 3 Strings (wrapper) / byte[] (generic) |
| `AUDIO_ARMREST_SCREEN_SINGER_NAME_SET` (`$Audio`, dev 1002) | — | — | byte[] artist (optional; absent on Song Plus) |
| `INSTRUMENT_TARGET_NEXT_PATHNAME_INFO_SET` | `0x43FA1008` | 1140461576 | byte[] road name (wrapper `sendNextPathName`) |

> Decimals confirmed by two independent fid tables (`Kom-BYDMate/KomCanMusic.kt`;
> `chanzp666-boop/lingshou fids-dilink4.txt`) and our `cluster-channel-inventory.md` /
> `cluster-text-channels.md`.

---

## 1. Music / now-playing card — strongest lead

Each project's sequence, listed separately (none was run on our car). All write to device
`1007`, title encoded **UTF-16LE, no BOM, cut on a whole UTF-16 unit, empty → " "**.

**Destroyer (`CarCluster.java`) — primary candidate; same 13.1.32 firmware line, in-app:**
`set(new int[]{fid}, BYDAutoEventValue)` once per field, `intValue` for ints and
`bufferDataValue` for the title, in order:
1. `INSTRUMENT_MUSIC_SOURCE_SET = <source>`
2. `INSTRUMENT_MUSIC_INFO_SET = <title bytes>`  (cap **246 B**)
3. `INSTRUMENT_RADIO_STATE_SET = 2`
4. `INSTRUMENT_MUSIC_STATE_SET = 1|2|3`
5. `INSTRUMENT_MUSIC_PLAYBACK_PROGRESS_SET = 0..100`
Resend the whole card **every 1.5 s** while playing (BYD's `MediaController` overwrites).
Pause sent twice then released; stop clears the title. **Source values: 1, 7, 11, 18
rendered; 26 or unset → blank** (BYD Destroyer 05). YT-Music used 1 (local), Spotify 18.

**DiPlay (`BydClusterSong.kt`) — via adb shell, one-shot per write:**
`setMediaState(1007, SOURCE=0x33F00030, 11)` → `setMediaState(1007, STATE=0x43E0000A, 1|2|3)`
→ `setMediaInfo(1007, TEXT=0x43FB1008, utf16le)` (cap 255 B). Source **hardcoded 11**
(`SOURCE_OTHERS`). Optional "gate": briefly launches `com.byd.mediacenter/.main.MediaActivity`
to put the ECU into display mode so the card appears, then restores the foreground app
(off by default; it flashes the screen). (DiPlay also has an *experimental, off-by-default*
worker that resolves the source fid by name and re-leases every 5 s — it actually **rejects**
0x33F00030 and wants 0x43E00030/0x38F00030; the default one-shot path above is what ships on.)

**BYDMate (`ClusterMusicSync.kt` / `ClusterMusicCard.kt`) — via adb shell:**
writes the fids the stock `MediaInfoSender` writes, resolved by name. **Source depends on
firmware: `11` (`SOURCE_OTHERS`) on platformized "UI7" firmware, `26` (`SOURCE_THIRD_PARTY`)
on older firmware.** On UI7 the cluster renders only 11, and stock firmware restores 26 on a
~10 s timer (blanks the card), so a UI7-only `watch` re-reads the source fid ~1 Hz and
rewrites when it changed; non-UI7 instead `reassert`s after an active-sessions change
(~500 ms stock blank). Title cap 254 B; title in INFO, artist optionally in the AUDIO singer
fid.

**Kom-BYDMate (`KomCanMusic.kt`):** writes **both** source fids
(`0x43E00030` and `0x33F00030`) with value **11**, then INFO (UTF-16LE), STATE, PROGRESS;
STOP on end. Good belt-and-braces source handling.

**Recommended first test:** generic path (DiPlay/Kom style) with **source 11 to both source
fids**, `setMediaInfo(1007, 0x43FB1008, utf16le)` title ≤246 B, state 1, resend ~1.5 s;
optionally try the DiPlay gate; confirm **by eye**. If 11 shows nothing, try 1 / 7 / 18.

**Delta vs the test tool (`src/ClusterText.java`, `music`/`lyrics`):** we already
assert `musicSource` → `musicState(1)` → `musicProgress(50)` *before* the name, so the order
is fine. The two real differences are: (a) we use source **6 (BT)** — switch to **11**;
(b) we call the **high-level** `sendMusicSource/sendMusicState/sendMusicName` reflection
wrappers — switch to the **generic** `setMediaState`/`setMediaInfo` (or `set(int[],EventValue)`)
writes, which is what every rendering project uses. Resolve fids by name; stop trusting `0`.

## 2. Lyrics — `sendThreeLineLyrics`, from FuoEvolve

FuoEvolve is the one project that drives lyrics, and it uses the **high-level reflection
methods** (the family our tool already has), in-app with a `ContextWrapper`:

- Preferred: `sendThreeLineLyrics(previous, current, next)` — a 3-line scrolling window,
  re-sent as position advances (100 ms loop). **On this branch it sends no source/state** —
  it just calls the method.
- Fallback ("DiLink-music-name", if three-line is absent or returns non-zero):
  `sendMusicName(current)`, and *here* it asserts a session first —
  `sendMusicSource(MUSIC_SOURCE_OTHERS)` then `sendMusicState(MUSIC_PLAY)` — reasserted every
  5 s (never re-sending the name, so scrolling isn't restarted). The `MUSIC_PLAY/PAUSE/STOP`
  and `MUSIC_SOURCE_OTHERS` values are read as **static int fields** off the device class.
- Clear: `sendThreeLineLyrics("","","")` (or `sendMusicName("")`) then `MUSIC_STOP`.

**Caveats:** being high-level wrappers, these carry the `isFocusOwner()` no-op risk on recent
firmware. The generic equivalent is `setMediaInfo(1007, 0x1F2A1008, …)`, but note the wrapper
takes **three separate Strings** whereas the generic text path writes a **single `byte[]`** to
the `…1008` buffer id — how three lines pack into one buffer is **unknown**, so prefer the
reflection method first. Our tool's `lyrics` command already calls `sendThreeLineLyrics(a,b,c)`
(matching FuoEvolve's preferred path); the only change worth making is to test with real
prev/current/next lines. Adding a source/state assertion on the three-line path would be
**our own experiment**, not something FuoEvolve does.

## 3. Album art / cluster image

**No `BYDAutoInstrumentDevice` image feature exists.** Two real mechanisms, both needing
AutoContainer (dead on our car):

- **BYDMate → AutoContainer file path (the real cluster cover):**
  1. Extract cover from `MediaMetadata` (`ALBUM_ART`/`ART`/`DISPLAY_ICON` bitmap, or local
     `content://` URI).
  2. Center-crop square, scale to **172×172** (fallback **128×128**), `compress(PNG, 100)`,
     must be **≤ 256 KiB** (`MAX_COVER_PNG_BYTES = 256*1024`); PNG magic validated.
  3. Stage atomically at container path
     `/storage/emulated/<user>/Download/.bydmate-artwork/<sha256>.png` (chmod 0644, `.nomedia`).
  4. Compute the **host-OS** path from Fission props: `fission_single_os=="1"` (our car),
     vm name empty/not a cell → root `/data/media` → `…/<user>/Download/.bydmate-artwork/<sha>.png`;
     dual-OS (`"0"`, vm name `cell…`) → `/data/cells/<vmName>-rw/data/media/…`.
  5. Binder, cleared calling identity, shell uid: `checkService("auto_container"|"AutoContainer")`,
     descriptor `android.os.IAutoContainer`, **txn 2 (`sendInfo`)**, parcel
     `[interfaceToken, int 2000, int 0, string hostPath]`; reply `readInt()==1` ⇒ OK; clear with
     path `"default"`. (op set/clear/reassert = 1/0/2.)
- **DiPlay → Presentation projection (not an image channel):** owns an `android.app.Presentation`
  on the cluster's public projection display (`DISPLAY_CATEGORY_PRESENTATION`, e.g.
  `fission_bg_xdjaVirtualSurface`, owned by `com.byd(.xdja).containerservice`) and draws its own
  dashboard (map, cover, speedo). Visible only while the cluster's projection/nav mode is on,
  which on DiLink-3 is itself an AutoContainer call (see §4) and on DiLink-5 the driver's menu.

**Verdict for our Dolphin: very likely dead** (AutoContainer bridge reported dead on single-OS).

## 4. Nav / road text — a LIVE lead on our car (no AutoContainer needed)

- **BYDMate `HudAmapClusterLoop.kt` — cars WITHOUT SOME/IP, using `com.example.amapservice`
  (exactly our car), a plain addressed broadcast, no AutoContainer, no helper:**
  `Intent("AUTONAVI_STANDARD_BROADCAST_SEND").setPackage("com.example.amapservice")` with
  `KEY_TYPE=10001`, **`TYPE=0`** (the adapter draws the card from a TYPE-0 broadcast and drops
  every other TYPE), `IS_BYD_MAP=false`, `IS_BYD_BAIDU_MAP=false`, `NEW_ICON`,
  `ROUNG_ABOUT_NUM`, `SEG_REMAIN_DIS`, `NEXT_ROAD_NAME`, `ROUTE_REMAIN_DIS`, `ROUTE_REMAIN_TIME`,
  plus the **preformatted `_AUTO` extras** `SEG_REMAIN_DIS_AUTO`, `ROUTE_REMAIN_DIS_AUTO`,
  `ROUTE_REMAIN_TIME_AUTO`.
- **DiPlay `BydClusterBridge.kt` — same broadcast but `IS_BYD_MAP=true` and, for
  `com.example.amapservice`, also switches the cluster to simple-navigation mode via
  AutoContainer** (`service call AutoContainer 2 i32 1000 i32 39 s16 ""`; 16/17/18 =
  full/half/off projection). DiPlay's `putDiLink3Text` adds the same `_AUTO` strings plus an
  `ETA_TEXT = "预计HH:mm到达"`. End frame uses `KEY_TYPE=10019` with `EXTRA_STATE=ended`,
  `EXTRA_IS_FOREGROUND=1`, `NEW_ICON=-1`, etc. Distance strings: `"300 m"` / `"1.2 km"`;
  duration `"7 min"`; the simple-nav cluster trims the first/last two chars of `ETA_TEXT`.

**The two projects disagree on `IS_BYD_MAP` and whether AutoContainer is required** for
`com.example.amapservice` — BYDMate drives the card with a broadcast **alone**. So nav is
**worth retrying on our car**, not a dead end. Our PLAN.md test 7 (broadcast → AmapService
parsed icon/300 m/"RAMA IV", logged "send to independent CAN", nothing shown) **possibly**
failed because our broadcast lacked the exact `TYPE=0` + `_AUTO` extras (and/or the right
`IS_BYD_MAP`), not necessarily because the cluster can't render it. Next test: replicate
BYDMate's exact TYPE-0 broadcast to `com.example.amapservice` with the `_AUTO` strings, no
AutoContainer.

- **Factory `BYDAutoInstrumentDevice` nav (DiPlay `BydFactoryNavigationOutput.kt`, HUD-test
  package only, visible output UNCONFIRMED even by its authors):** `sendAutoNaviStatus(2)` →
  `set([INSTRUMENT_FRONT_CROSSING_DISTANCE_SET, INSTRUMENT_GUIDE_INFO_SIMPLE_SET,
  INSTRUMENT_GUIDE_INFO_AND_ROAD_AHEAD_DISTANCE_SET], BYDAutoEventValue{intArrayValue =
  [distance, turn, turn]})` → `sendAutoNaviStatus(1)`. Our tool's `road` command uses
  `sendNextPathName` + `sendAutoNaviStatus` + `sendSimpleGuidanceInfo` — high-level methods no
  project uses to render; weakest lead. The broadcast route above is the one to try.

---

## What this means for OUR Dolphin

| Content | Best path to try | Prognosis |
|---|---|---|
| **Song title / now-playing card** | generic `setMediaState/setMediaInfo` (or `set(int[],EventValue)`) to 1007, **source 11** (both source fids), UTF-16LE title ≤246 B, state 1, resend ~1.5 s; optional DiPlay gate | **Best remaining shot.** Watch for the `isFocusOwner` no-op; confirm by eye, not `0`. Untested on our car. |
| **Three-line lyrics** | `sendThreeLineLyrics(prev,cur,next)` (FuoEvolve) | Plausible; same no-op risk. Our `lyrics` command already matches the working path. Untested. |
| **Album art / image** | AutoContainer `sendInfo(2000,0,png-path)` (BYDMate) | **Very likely dead** — AutoContainer bridge reported dead on this single-OS car. |
| **Nav road/turn card** | BYDMate TYPE-0 AMap broadcast to `com.example.amapservice` + `_AUTO` strings, **no AutoContainer** | **Live lead** — retry with the exact extras before concluding anything. |

Next tests (parked/P, display-only, auto-clear), in priority order:
1. Rewrite `music` to the generic writes, source **11**, `setMediaInfo` 0x43FB1008 UTF-16LE,
   resend ~1.5 s; confirm **by eye** (the `0`/no-render ambiguity is the whole point).
2. Replicate BYDMate's exact TYPE-0 `AUTONAVI` broadcast to `com.example.amapservice` with the
   `_AUTO` strings — this needs no AutoContainer and may un-stick test 7.
3. If music renders, add artist (AUDIO 1002 singer fid), progress, and `sendThreeLineLyrics`.
4. Confirm AutoContainer is still `no AutoContainerNative` on current fw before writing off
   album art for good.

---

## Sources

Files **read in full / in the relevant part**:
- **DiPlay** `shihabal3amri/DiPlay` (pkg `com.shilapi.xcertplay`):
  `shared/.../hud/BydClusterSong.kt`, `BydCarPlayCall.kt`, `BydClusterNaviMode.kt`,
  `BydClusterBridge.kt`, `BydAmapAdapter.kt`, `BydOemClusterNavi.kt`,
  `BydFactoryNavigationOutput.kt`; `common/.../ClusterMapPresentation.kt`.
- **BYDMate** `AndyShaman/BYDMate` (pkg `com.bydmate.app`):
  `media/ClusterMusicFids.kt`, `media/ClusterMusicCard.kt`, `media/ClusterMusicArtwork.kt`,
  `media/ClusterMusicSync.kt`, `helper/ClusterCoverWriter.kt`, `helper/ClusterCoverPolicy.kt`,
  `helper/HelperBinderProtocol.kt`, `hud/HudAmapClusterLoop.kt`.
- **Kom-BYDMate** `KokoMoko/Kom-BYDMate` `app/.../hud/KomCanMusic.kt` (fids; both source fids = 11).
- **FuoEvolve** `feeluown/FuoEvolve`
  `androidApp/.../org/feeluown/mobile/BydInstrumentLyricsPublisher.kt`.
- **Destroyer** `rushiforai/morphe-archive`
  `examplepatches/darkfakinaway69/ytmusic-spotify-for-byd-destroyer/`:
  `docs/DETAILS.md` and `extensions/.../cluster/CarCluster.java` (the `set(ids,value)` writer,
  title cap, `Allowed` ContextWrapper); `ClusterRelay.java`/`ClusterStarter.java` seen by name.
- **SDK skeleton** `luizfasiqueira/byd-car-sdk` `sdk-hal/.../AbsBYDAutoDevice.java` (`get`/`set`),
  `.../BYDAutoFeatureIds.java`, `.../instrument/BYDAutoInstrumentDevice.java` (thin stub).
- **Dolphin-specific** `wheregoes/byd-dolphin-hacking` `docs/driver-display.md`.
- Companion docs in this repo: `cluster-channel-inventory.md`, `cluster-text-channels.md`,
  `cluster-debug-app.md`, `cluster-can-feasibility.md`; on-car results are in `driver-display.md`.

Found by code search but **not opened** (names/decimals only): `leminhtran8668/BydLauncherMap`
smali (`sendThreeLineLyrics`; `INSTRUMENT_THREE_LINE_LYRICS_SET` compiled `0x0` — consistent
with a stub SDK, not proof of runtime injection); `chanzp666-boop/lingshou fids-dilink4.txt`;
`sunlixWhyNotAvailable/byd-turnsignal-cameraview MusicMetadataRuntime.java`.
