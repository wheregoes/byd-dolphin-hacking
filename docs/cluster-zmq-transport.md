# Cluster CZMQ Transport — Socket Roles, Message Format, Reachability

> **FIRMWARE-DERIVED / UNCONFIRMED ON THE CAR.** Everything below is recovered by
> static disassembly of `libBydDataSource.so` (aarch64, stripped, but with C++ mangled
> symbols). Nothing was run on or read from the vehicle. Socket types, endpoints,
> bind/connect direction and message framing are decoded from the `.text`/`.rodata`
> of the binary; they are hypotheses to verify on a bench/car before relying on them.
> On-car observations referenced here come from prior sessions (the proven HH:MM:SS
> call-timer result), not from this analysis.

Binary analysed: `scratchpad/qtre/libBydDataSource.so` == `scratchpad/gbso/libBydDataSource.so`
(identical, md5 `ff8ddb2b7f5f72b6d0371190a7866dbb`). Source path leaked in `.rodata`:
`container/BydCluster/apps/BydDataSource/src/data_source/zmq/zmq_worker_thread.cpp`.
Links CZMQ (`zsock_*`, `zmsg_*`, `zframe_*`, `zpoller_*`). No `zsock_connect` is
imported — CZMQ encodes bind-vs-connect in the endpoint-string prefix
(`@`=bind, `>`=connect, bare=socket-type default).

---

## 1. The three ZMQ sockets (decoded from disassembly)

| Socket | CZMQ call (addr) | Type | Endpoint (`.rodata`) | Direction | Role |
|---|---|---|---|---|---|
| **Data IN** | `zsock_new_sub_checked` @`0x174084` (ZmqRecvThread::ThreadFunction) | **SUB** | `>tcp://192.168.195.2:8889` (`0x34c1a`) | **CONNECT** (`>` prefix) | receives the live data feed; then loops `zsock_set_subscribe` over `g_ZmqDataArray` to subscribe per-topic |
| **Data OUT** | `zsock_new_pub_checked` @`0x173c58` (BydZmqPublisher::Init) | **PUB** | `>tcp://192.168.195.3:6666` (`0x30ba2`) | **CONNECT** (`>` prefix) | publishes outbound to the peer domain |
| **Request/Reply** | `zsock_new_checked(type=6)` @`0x174b5c` then `zsock_bind` @`0x174e90` (ZmqWorkerThread::ThreadFunction) | **ROUTER** (`type=6`) | `tcp://127.0.0.1:49160` (`0x3307c`) | **BIND** | loopback request/reply server for Diagnose / DeveloperMode / Assert commands |

Decisive facts:

- **49160 is a ROUTER that this process BINDS on loopback.** It is *not* the display-data
  feed. The worker loop does `zmsg_recv` → `zmsg_popstr`(identity) → `zmsg_popstr`(command
  string) → `zmsg_pop`(payload frame) → look the command up in a small `std::map<string,int>`
  (keys built inline in `ZmqWorkerThread::Init`) → dispatch to `DiagnoseHandler` /
  `DeveloperModeHandler` / `InitiaiveAssertHandler` → `ZmqDataWrapper::ProcessBusinessReply`
  → reply back to the caller's identity. Backing strings confirm scope: `DiagnoseReq`,
  `send DiagnoseHandler to business ...`, `can not find diagid root id is %d`,
  `Failed to register BusinessDeveloper DEVELOPER LOG_LEVEL!`. **This is a UDS/diagnostic +
  developer-mode channel, not an arbitrary DataItem/string setter.**
- **The actual display-data feed is the SUB socket, and it CONNECTs outward to
  `192.168.195.2:8889` — it never binds.** So a local process cannot "become" the feed by
  connecting; something else (a broker/the peer domain) binds `8889`. No `@`-prefixed
  (bind) endpoint for `8889`/`6666` exists anywhere in this binary, and `gbacqservice`
  itself contains no `zsock_*` calls (it relies on this `.so`), so the bind side of the
  inter-domain bus lives in a separate binary not in our dump (a ZMQ proxy/broker, likely).

### Inbound data path (SUB → DataItem)
`ZmqRecvThread` `zmsg_recv`s a message, and `ZmqDataWrapper::ProcessPayloadData(nMsgId,
nChannel, payload, len)` reassembles multi-part payloads and hands them to the business
layer via `byd_utils::MessageQueue::sendMsg(id, channel, payload)` (an in-process queue).
`BusinessUi` then decodes and calls `DataItemWrapper::SetDataItem_{INT,BOOL,REAL,STRING}`
and/or `BusinessUi::OnStringPropertyModify(name,value)`. So the inter-domain SUB bus *can*
carry string updates to display items — but only as published by whoever binds `8889`.

---

## 2. Message format

Two distinct wire formats:

**(a) Data bus (SUB `8889` / PUB `6666`) — the DataItem feed.** Envelope fields (from
`.rodata` format strings): `nMsgId=%u,nChannel=%u,nActionId=%u`, plus `m_nDataLen`,
multi-frame reassembly (`wrong data continue len=%d,funcId=0x%08X,m_nDataLen=%d`). The PUB
send primitive is `BydZmqPublisher::BydZmqPublisherSend(char* topic, const void* data, int
len)` @`0x173ccc`: `zmsg_new` → `zmsg_addmem(payload)` → `zstr_sendm(topic)` →
`zmsg_send`. So on the wire: **frame 1 = topic string** (the subscribe filter, a pub/filter
id), **frame 2 = binary payload** carrying the `{nMsgId,nChannel,nActionId,dataLen,data}`
struct. Exact struct byte-layout not fully recovered here; the field *names/order* above are
authoritative, the C packing is not.

**(b) ROUTER (`49160`) request/reply.** Multipart: `[client identity][command string]
[payload frame]`. Command string is matched against the worker's `std::map<string,int>`;
unmatched → logged `can not find diagid root id is %d`. Payload is handed to a per-command
handler and a reply is routed back. Commands are diagnostic/developer, not display fields.

**(c) Plugin-message side-channel.** Exported C API:
`BydDataSourceSendPluginMsgString(id, const char*)` → `BydDataSourceModule::SendPluginMsg_STRING`
→ `PluginMsgManager::SendStringMsg(id, str)` @`0x1626a0`. That function calls
`GetMsgItem(id, type=4)`; if the id is registered it invokes the item's **registered
business handler via vtable+0x20** (`blr`) with `(id, str)` — i.e. it dispatches to an
in-process handler, it does **not** itself open a socket or set a DataItem. The id space is
`RECV_MSG_ID_*` and the confirmed ids are **control/animation/boot events**, not text
fields: `RECV_MSG_ID_QML_LOAD_COMPLETE`, `RECV_MSG_ID_MENU_DISPLAY_PAGE`,
`RECV_MSG_ID_NAVI_FULL_SWITCH_ANIM`, `RECV_MSG_ID_IVI_BOOT_COMPLETED`,
`RECV_MSG_ID_POWERON_ANIM`, `RECV_MSG_ID_THEME_SWITCH_ANIM`, `RECV_MSG_ID_DAY_NIGHT_ANIM`,
`RECV_MSG_ID_QTSTR_COMPLETE`, `RECV_MSG_ID_DRIVEINFO_DISPLAY_PAGE`. The only string plugin
sink that reaches free text is the debug `testString` item
(`callbackPluginMsgReceivedString` → `OnStringPropertyModify`), and per the prior RE
`testString` is **not bound in either production theme QML** — it would set a property
nothing paints.

---

## 3. Plugin-string vs the CAN status gate

`SendStringMsg` routes to a registered handler keyed by `RECV_MSG_ID_*`. None of the
recovered ids map to `phoneInfoString` / `mediaInfoString` / `radioInfoString` /
`nextRoadName`. Those free-text fields are fed from **CAN 0x43F** sub-buffers and are
**display-gated by the CAN 0x43E phone/media status flag** (prior RE:
`updateMediaInfoDisplay m_can43ePhoneStatus=…`, `hide Phone Status mediaPhoneBuf…`). The
plugin-string channel does **not** assert that gate and does **not** write those buffers, so
it cannot bypass the CAN gate — it simply isn't wired to those items. The generic
`OnStringPropertyModify(name,value)` sink exists, but on the data bus it is driven by the
business decoders; the only exposed plugin route into it is `testString`, which is unpainted.

**Conclusion for Q3: the plugin-message string path is NOT a usable way to set the visible
text fields, gate-bypass or otherwise. It carries control events.**

---

## 4. Reachability from a normal/shell Android app

- **Loopback ROUTER `127.0.0.1:49160`:** an unprivileged app can in principle `connect()` a
  TCP/DEALER socket to a loopback port with no special permission *if the port is open in
  that app's network namespace*. BUT (a) it's a Diagnose/Developer/Assert channel, not a
  text setter, and (b) under the dual-OS hypervisor each guest has its own `127.0.0.1`, so
  an app in the Android/IVI guest reaching `127.0.0.1:49160` would hit an IVI-local instance
  (if one runs there), **not the cluster guest's instance**. It does not paint the cluster.
- **Inter-domain data bus `192.168.195.2:8889` / `.195.3:6666`:** these are the Fission
  hypervisor virtual-ethernet addresses between the IVI and cluster guests. Reaching them
  requires routing onto that vEth, which is a system-level interface, and the feed is
  CONNECT-based to a broker — a normal app has neither the route nor (presumably) the
  SELinux domain. Not a casual-app path.
- **Linking `libBydDataSource.so` (the sanctioned client API):** possible for any process
  that can load it, but as shown it only sends `RECV_MSG_ID_*` events, not arbitrary text.
- No hard evidence of a specific permission string or SELinux domain was recovered for
  `49160` in this binary; treat UID/SELinux reachability as **unknown, verify on-car**.

---

## 5. SINGLE-OS REALITY CHECK (the decisive limitation)

This binary is the **BYD Fission dual-OS / hypervisor** build. Direct evidence in this very
`.so`: the string `fission_screencap -p -s cluster /data/logs/cluster_fission_screencap_%s.png`,
and (from prior RE) `libBydCluster.so` carries `FissionDataReceiver` / `FissionEventListener`
and the image ships `init.fission_host.rc`. The 1920×720 render surface is the dual-OS
cockpit, not an 8.8″/1280×480 Dolphin panel.

The entire ZMQ fabric here is an **IVI-guest ↔ cluster-guest link inside one SoC under the
hypervisor**:
- `192.168.195.2`/`.3` are the inter-**guest** virtual ethernet. They exist **only when both
  the IVI and the cluster are VMs on the same Fission SoC.**
- `127.0.0.1:49160` is an intra-guest loopback diagnostic port.

**On a single-OS Dolphin where the instrument cluster is a separate physical ECU** (the
working assumption for this car), there is **no hypervisor vEth and no shared SoC**, so:
- `192.168.195.2:8889` / `.195.3:6666` do not exist as an IVI→cluster path.
- `127.0.0.1:49160`, if present at all, is IVI-internal and never crosses to the cluster ECU.
- The only IVI→cluster channel is **physical CAN**.

This matches the on-car evidence exactly: the **HH:MM:SS call timer rendered** because
`callTime*` is CAN-driven; **custom text and turn arrows did not**, because `phoneInfoString`
needs CAN 0x43F text *plus* the CAN 0x43E status gate, and `nextRoadName`/arrows need the navi
state — all on CAN, none reachable via ZMQ on this car.

---

## 6. VERDICT

**Is the ZMQ / plugin-message string sink a viable Android-reachable path to show arbitrary
text on the cluster?**

- **On single-OS Dolphin (this car): NO.** The ZMQ bus is a Fission dual-OS IVI↔cluster
  transport. With a separate physical cluster ECU there is no vEth and no loopback bridge to
  it; the cluster is fed over CAN only. The ZMQ/plugin path is a dead end here. The sole
  remaining custom-text avenue is CAN 0x43F + 0x43E (and it is gated), i.e. the raw-CAN
  injector (`com.byd.clusterdebug` / `BYDAutoTestDevice`), not ZMQ.
- **On a dual-OS cockpit build (not this car): PARTIALLY, and not for free text.** The SUB
  data bus does carry string DataItem updates, but it is published by a broker on the
  inter-guest vEth, which a normal app cannot reach; the loopback `49160` is a diagnostic
  ROUTER, not a text setter; and the plugin-string API only carries `RECV_MSG_ID_*` control
  events. No clean "set arbitrary cluster string" primitive is exposed to an unprivileged
  app over ZMQ even there.

**Net:** the string sink exists in firmware but is **not an Android-reachable arbitrary-text
path**, and on the single-OS Dolphin the ZMQ transport almost certainly isn't even present
between IVI and the real cluster.

---

## 7. ON-CAR read-only probes (to run later; still OFFLINE/analysis-only here)

Verify liveness/role before investing further. All read-only:

```sh
# Does the loopback ROUTER even exist on the IVI? (expect: likely absent, or IVI-internal)
adb shell ss -tlnp 2>/dev/null | grep 49160

# Is there any Fission inter-guest vEth? (expect: absent on single-OS)
adb shell ip -4 addr 2>/dev/null | grep -E '192\.168\.195\.'
adb shell ip route 2>/dev/null | grep -E '192\.168\.195\.'

# Is this a single-OS build? (expect: single_os=1/true)
adb shell getprop | grep -Ei 'fission_single_os|build.car.series|product.inswver'

# Which processes link the data-source lib / bind ZMQ ports
adb shell ss -tlnp 2>/dev/null | grep -E ':(8889|6666)\b'
adb shell ps -A 2>/dev/null | grep -iE 'gbacq|cluster|datasource'
```

If `49160`/`.195.x` are absent and `fission_single_os` is set, the ZMQ path is confirmed
non-existent on this car and only the CAN route (0x43F/0x43E, gated) remains to pursue.
