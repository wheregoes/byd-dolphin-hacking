# Cluster Qt Renderer — Reverse Engineering (RECEIVER side)

> **FIRMWARE-DERIVED / UNCONFIRMED ON THE CAR.** Everything below is recovered by
> static analysis of firmware binaries and Qt resource bundles only. Nothing was
> run on, or read from, the vehicle. Treat every field name, CAN id, endpoint and
> binding as a hypothesis to be verified on a bench/car before relying on it.
> Where a point is cross-checked against prior on-car observations it is marked
> `[matches on-car]`.

## Scope / what is new here

All prior analyses looked at the **sender** (Android head unit → cluster: what
`BYDAutoInstrumentDevice` can write). This pass reverses the **receiver** — the Qt
cluster renderer itself — to recover its *input contract*: which display fields
exist and what data source feeds each.

## Files analysed

Extracted via `debugfs` from `fw/system.img` into `scratchpad/qtre/`:

| File | Size | Role |
|------|------|------|
| `/system/lib64/libBydCluster.so` | 31 MB | Qt render engine + `DataSourceManager` (QML context object). **Not stripped, has debug_info** — authoritative for the contract. |
| `/system/lib64/libBydDataSource.so` | 1.7 MB | Cluster-side data engine: CAN parser (`BusinessUi`), ZMQ worker/publisher, plugin-msg bridge. Exposes the `BydDataSource*` C client API. |
| `/system/lib64/cluster_theme1.rcc` / `cluster_theme2.rcc` | 126 / 118 MB | Qt resource bundles (QML + PNG). Two visual themes; QML is zlib-compressed inside. |
| `/system/lib64/commonTranslate.rcc` | 1.9 MB | Localised label strings (warm-tips, units, etc.). |
| `/system/bin/qtandroidnative` | 65 KB | Qt-on-Android native launcher (stripped). |
| `/system/priv-app/ClusterDebug/ClusterDebug.apk` | 4.9 MB | `com.byd.clusterdebug` — a CAN-frame injection test harness. |

Toolchain markers: **Qt 5.15.2** (`/usr/local/Qt5.15.2_open/...`, open-source Android
build), aarch64, CZMQ (`zsock_bind` / `zsock_set_subscribe`).

---

## 1. How the renderer receives data (transport)

The QML scene is driven by a single `QObject` context property exposed to QML as
**`DataSource`** (C++ class `DataSourceManager` in `libBydCluster.so`). Every display
element binds to a `Q_PROPERTY` on `DataSource` (e.g. `text: DataSource.odoValue`).
Each property is backed by a numeric item id `DATA_ITEM_ID_*` (**572 of them**) and
emits an `xxxChanged()` signal.

Data reaches `DataSourceManager` through `libBydDataSource.so`, which runs **inside the
cluster process** and offers three inbound channels:

1. **CAN bus** — `CanDataWrapper` / `CanHandleReadThread` read CAN frames; `BusinessUi`
   decodes them and calls `DataItemWrapper::SetDataItem_{INT,BOOL,REAL,STRING}()`,
   which updates the matching `DataSource` property. This is the primary feed for
   nearly all 572 items. Decoders are keyed by CAN id (e.g. media/phone/radio text
   from **CAN 0x43F**, status flags from **CAN 0x43E**, media source from **0x33F**;
   many `0x_0E / 0x_1E / 0x_3F` ids referenced).
2. **ZMQ (CZMQ pub/sub)** — `ZmqRecvThread` / `ZmqDataWrapper` / `BydZmqPublisher`.
   Framing: `nMsgId=%u, nChannel=%u, nActionId=%u`. Endpoints found as literals:
   - `tcp://127.0.0.1:49160` — **local loopback**, IVI Android process ↔ cluster process (same SoC).
   - `tcp://192.168.195.2:8889`, `tcp://192.168.195.3:6666` — inter-domain / inter-ECU links.
3. **Plugin messages** — a typed side-channel layered on ZMQ:
   `DataSourceManager::sendPluginMsg{Id,Int,Bool,Real,String}(id, value)` and inbound
   `callbackPluginMsgReceived{Int,Bool,Real,String}(int id, …)`
   (log string: `[callbackPluginMsgReceivedString] id=%d, value = %s`).
   The id namespace here is `RECV_MSG_ID_*` (≈30 ids: menu pages, animations, boot
   events, `RECV_MSG_ID_CLUSTER_DEBUG`, `RECV_MSG_ID_TEST1` …) — mostly control/event,
   **not** the 572 display items. **QML itself can emit these** (seen in theme QML:
   `DataSource.sendPluginMsgInt(DataSource.RECV_MSG_ID_POWERON_ANIM, …)`), so the link
   is bidirectional.

There is also a **generic string setter** inside the data engine:
`BusinessUi::OnStringPropertyModify(std::string name, std::string value)` — a name→value
string injection point (fed by the plugin-string / ZMQ path).

### Android-reachable input — confirmed

- **Exported C client API** (`libBydDataSource.so`): `BydDataSourceInit/DeInit`,
  `BydDataSourceSendPluginMsg{,Int,Bool,Real,String}(id, value)`,
  `BydDataSourceGetDataItem{String,Int,Real,Bool}(id)`, plus a received-callback
  registration. Any on-device process (the normal `com.byd.bydcluster` glue, via JNI)
  links this to push plugin messages and read items over the loopback ZMQ socket.
- **Raw CAN injection via a shipped debug app** `com.byd.clusterdebug` (`[matches on-car]`
  capability): `ClusterDebugService` registers a broadcast receiver for action
  **`com.byd.cluster.spi`**; `BroadcastReceiverCAN` takes a string extra `normal` or
  `wholeFrame` (comma-separated hex bytes), converts to a byte[] and calls
  `BYDAutoTestDevice.getInstance(ctx).set({0xAA00020F}, BYDAutoEventValue{bufferDataValue})`.
  i.e. an Android broadcast injects an **arbitrary raw CAN frame** onto the cluster bus.
  This means any `DATA_ITEM` whose CAN decoder is known can be driven from Android by
  crafting the frame — including the multi-frame **0x43F** text payload.

---

## 2. The input contract — display fields → data source

The complete machine-readable list of 572 item ids is in
`scratchpad/qtre/data_item_ids.txt`. The high-value subset (text / selectable / the
on-car-relevant fields) is below. "Feed" is firmware-derived.

### Genuine FREE-TEXT fields (arbitrary characters, painted as `text:`)

| QML binding (`DataSource.`) | Item id | Feed (firmware-derived) | Notes |
|---|---|---|---|
| `phoneInfoString` | `DATA_ITEM_ID_PHONE_INFO_STRING` | CAN **0x43F** phone sub-buffer (`mediaPhoneBuf.c_str()`), display gated by phone status on **0x43E** | caller / phone line text. **Painted in both themes.** |
| `mediaInfoString` | `DATA_ITEM_ID_MEDIA_INFO_STRING` | CAN **0x43F** music sub-buffer (`mediaMusicBuf`), gated by media source **0x33F** | now-playing track text |
| `radioInfoString` | `DATA_ITEM_ID_RADIO_INFO_STRING` | CAN **0x43F** radio sub-buffer (`mediaRadioBuf`) | station / RDS text |
| `nextRoadName` | `DATA_ITEM_ID_…` (navi) | navi message (`BusinessUi::sendNaviMessage`) | turn-by-turn road name |
| `dmsUserName` | `DATA_ITEM_ID_DMS_USER_NAME` | string item; used as `dmsUserName + " " + Translate…` | driver-monitoring user name |
| `journeyMileText` / `journeyTimeText` | `DATA_ITEM_ID_JOURNEY_MILE_TEXT` / `…TIME_TEXT` | string items | trip, likely pre-formatted numbers |
| `testString` | `DATA_ITEM_ID_TEST_STRING` | plugin-string (`callbackPluginMsgReceivedString`) → `OnStringPropertyModify` | **debug/test free-text item; NOT bound in either production theme QML** (recovered → appears unpainted) |

### "Text/Name" fields that are actually ENUM CODES (predefined localised strings, NOT free text)

These have string-ish names but QML compares them to integer ids (`=== 0x117`, `=== 0x02`, `=== 1`),
so the renderer selects a fixed translated string from `commonTranslate` / `TranslateStr`:
`accRemoteText` (`=== 0x117/0x187/0x188`), `dilinkName` (`=== 0x02`), `warmTipText` (`=== 1`),
`adasTextTip` (`!== 0`), `commonWarningInfoId`, `speedUpTipText`, `chargeTip` (tip-id driven).
Do **not** treat these as free text.

### Call / phone display (the on-car-proven path) `[matches on-car]`

| Binding | Item id | Feed | Type |
|---|---|---|---|
| `callTimeHour` / `callTimeMinute` / `callTimeSecond` | `DATA_ITEM_ID_CALL_TIME_{HOUR,MINUTE,SECOND}` | CAN numeric | integer |
| `callTimeDisplay` | `DATA_ITEM_ID_CALL_TIME_DISPLAY` | CAN flag | show/hide |
| `callType` | `DATA_ITEM_ID_CALL_TYPE` | CAN enum | call-type code |
| `phoneInfoString` | (above) | CAN 0x43F | free text, gated by phone status |

This matches the recorded on-car result exactly: numeric values render as an
**HH:MM:SS call timer** (driven by `callTime*`), while *custom text did not show*. The
firmware shows why: `phoneInfoString` is painted but its visibility is **gated by the
phone-status flag on CAN 0x43E** (`updateMediaInfoDisplay m_can43ePhoneStatus=…`; log
`hide Phone Status mediaPhoneBuf…`). Pushing text without also asserting the status
flag leaves it hidden. Likewise turn-by-turn (`nextRoadName` + navi arrows) is gated by
`naviType` / navi-anim state, explaining why turn arrows did not appear.

Other notable groups among the 572 items (CAN-fed): speed/`accSpeedValue`, `odoValue`,
`powerBatterySoc`, tyre pressure/temp (`lfTirePressureValue`…), `outsideTemp`, gear,
energy/charge, ADAS radar targets, a large warning-light bank (`*Light` / `*LightColor`),
and `commonWarningInfoId` (selects a warning graphic + translated text).

---

## 3. Are these the Dolphin, or other-model leftovers?

**Firmware-derived finding: this is the GENERIC "BydCluster" Dilink renderer, not a
Dolphin-specific build. It is model-selectable at runtime.**

- **Render surface: 1920×720** (QML `Window`/root `width:1920 height:720`, 4× in each
  theme; sub-components at 600×281 etc.). No 8.8″/1280×480 root was found.
  ⚠️ This **conflicts with the working assumption of a 1280×480 / 8.8″ Dolphin cluster** —
  flag for physical verification. Either the image targets a different trim/screen, the
  Dolphin cluster is actually 1920×720, or runtime scaling applies.
- **No reliable Dolphin/F50 marker.** Earlier `F50`/`ea1` byte hits were inside
  compressed image data (surrounded by binary garbage) → coincidental, **retracted**.
- Model/flavour is chosen at runtime: the debug app and config read
  `ro.build.car.series`, `ro.build.system.fission_single_os`,
  `apps.setting.product.inswver`; `BydConfigInfo` loads a per-car `config.xml`
  (`GetConfig_*`). Two themes (`cluster_theme1/2`) + multi-language `commonTranslate`
  confirm a shared multi-model/multi-language bundle.
- Runs under **BYD "Fission" dual-OS/hypervisor** (`libBydCluster` contains
  `FissionDataReceiver`, `FissionEventListener`, `FissionUtils`, `fission_input_filter_data`;
  `init.fission_host.rc` present in the image). Qualcomm-class cockpit.

**Does the contract apply to this car?** Indirectly yes: the `callTime*` HH:MM:SS timer
that was proven on the user's Dolphin is defined exactly here, so this renderer is the
one running on the car — but the resources themselves are the shared multi-model bundle,
and the 1920×720 surface should be reconciled with the physical panel.

---

## 4. Verdict — does the receiver reveal a NEW feedable field/path?

**Yes.** Three things the sender-side (typed `BYDAutoInstrumentDevice` setter list) could
not show:

1. **Genuine free-text display fields exist and are painted**: `phoneInfoString`,
   `mediaInfoString`, `radioInfoString`, `nextRoadName`, `dmsUserName` — fed as raw
   character buffers, chiefly from **CAN 0x43F** multi-frame sub-buffers. The sender list
   does not expose these as free-text setters, but the *renderer will paint whatever
   bytes arrive on 0x43F* (phone/music/radio), provided the matching **0x43E status flag**
   is set. This is the most promising custom-text path.
2. **A generic string-injection entry** — `BusinessUi::OnStringPropertyModify(name, value)`
   reachable via the plugin-string channel (`BydDataSourceSendPluginMsgString(id, QString)`
   → `callbackPluginMsgReceivedString`) over loopback ZMQ `tcp://127.0.0.1:49160` — a
   name/value string path distinct from the typed CAN setters.
3. **A shipped Android raw-CAN injector** (`com.byd.clusterdebug`, broadcast
   `com.byd.cluster.spi` → `BYDAutoTestDevice.set(0xAA00020F, bytes)`): lets an Android
   app put an arbitrary CAN frame on the cluster bus, i.e. reach *any* of the 572 items
   whose frame layout is known — including crafting 0x43F+0x43E to force phone free text.

**Caveat / why on-car "custom text" failed:** free-text fields are display-gated by
status/enum flags on companion CAN ids (phone 0x43E, navi `naviType`). The new path is
"set the text buffer **and** assert its status flag," which the sender-only view missed.
All of this is firmware-derived and must be bench-verified before trusting it.

### Next verification steps (bench/car, out of scope here)
- Confirm the exact 0x43F frame layout (func/sub-id bytes `Bx/Cx/Dx`, charset, length) and
  the 0x43E status bit for phone/media/radio.
- Confirm whether `com.byd.cluster.spi` broadcast and `BYDAutoTestDevice` are reachable
  without system/signature permission.
- Reconcile 1920×720 with the physical Dolphin panel.
