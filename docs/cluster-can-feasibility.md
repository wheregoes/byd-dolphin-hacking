# Driving the Instrument Cluster Directly Over CAN — Feasibility

> **FIRMWARE-DERIVED / UNCONFIRMED.** Everything below comes from reading local
> firmware and decompiled APKs only. **Nothing here was tested on the car**, and
> this analysis explicitly does **not** send any CAN frame, connect to the car,
> or touch the vehicle in any way. Treat every "works / doesn't work" claim as a
> hypothesis from static analysis until proven on a bench — not on a car in use.
>
> **SAFETY:** Raw CAN injection can disturb safety-critical messaging (speed,
> warning lights, braking-adjacent ECUs). See the RISK section at the bottom
> **before** considering any live experiment. This document is analysis, not a
> how-to for sending frames.

Date: 2026-12-29
Car: BYD Dolphin, DiLink 3.0 (`6125f`), **single-OS** (`ro.build.system.fission_single_os = 1`)

---

## TL;DR Verdict

Direct "raw CAN to the cluster" is **not practically achievable on this car from
what the firmware exposes**, and is **dangerous to attempt**. The plumbing to put
bytes onto the bus exists and is reachable without root — but the two things that
would make it actually drive the cluster are **absent from firmware**:

1. the **raw CAN arbitration IDs + payload layout** for cluster-display signals
   (these live in the **MCU firmware**, not in any APK on the system), and
2. evidence the **MCU will relay** a locally-simulated frame to the cluster
   rather than filter it (the firmware notes strongly suggest safety-critical
   frames are filtered).

So the realistic answer is: **you can inject bytes; you cannot currently aim them
at the cluster**, because the cluster's CAN identity is defined behind the MCU and
not derivable from these artifacts.

---

## 1. The documented injection mechanism (no root)

**Mechanism:** a broadcast → privileged-app → BYDAuto "test" device call.

- App: **`com.byd.clusterdebug`** (`ClusterDebug.apk`, firmware path
  `/system/priv-app/ClusterDebug/` per `driver-display.md`).
- It registers a receiver for the broadcast **`com.byd.cluster.spi`** and, on
  receipt of a hex string (`normal` or `wholeFrame` extra), injects the bytes via:
  ```
  ClusterDebugService → BroadcastReceiverCAN
      → BYDAutoTestDevice.set(TEST_SIMULATE_DOWN_SET, bufferData)
  ```
- Feature IDs (from `BYDAutoFeatureIds.Test`, per `light-control.md`):
  - `TEST_SIMULATE_DOWN_SET = 0xAA00020F`  (SOC → MCU, i.e. "downlink", actuation)
  - `TEST_SIMULATE_UP_SET   = 0xAA000210`  (uplink)
- Permission required: **`android.permission.BYDAUTO_TEST_SET`**, which
  `ClusterDebug` holds. The ADB shell (UID 2000) does **not** hold it — the trick
  is that *shell fires the broadcast* but *the privileged app does the inject with
  its own permission*. This is why the hack notes call it "no root needed."

**Is that app present on this firmware?** The injector app itself
(`ClusterDebug.apk`) is **not** in the three APKs supplied for this analysis, but
it is referenced as installed: **`BydDevelopmentTools`** explicitly launches it
(`sources/a/a/a/f0.java`):
```java
new ComponentName("com.byd.clusterdebug", "com.byd.clusterdebug.MainActivity")
new ComponentName("com.byd.bydcluster",  "com.byd.bydcluster.BydClusterActivity")
```
and `driver-display.md` records it at `/system/priv-app/ClusterDebug/`. So the
mechanism's entry point is plausibly present on this car (UNCONFIRMED here).

**Important contradiction in the source docs — resolved toward caution:**
- `driver-display.md` has a section titled *"CAN Bus Injection (VCDS-Style) —
  WORKS!"* claiming the path is functional.
- But its own earlier test (same file) says the broadcast produced **"No visible
  effect in logs"**, and the more analytical `light-control.md` is explicit:
  > "Bytes are delivered to the MCU. **However** the byte format expected by
  > `TEST_SIMULATE_DOWN_SET` is a **raw CAN frame** (arbitration ID + data bytes)…
  > The CAN arbitration IDs … are **proprietary — not present in any decompiled
  > APK** (translation happens in MCU firmware)… **Without knowing the raw CAN
  > frame format, injection produces no effect**… the MCU likely **filters
  > simulated frames for safety-critical signals**."

The only thing actually demonstrated is a **logcat line showing bytes reaching the
`set()` call** — that proves the pipe is open, **not** that the cluster changed.
The honest reading is: **plumbing yes, effect on cluster unproven and probably
blocked.**

---

## 2. Can the supplied CAN apps SEND, or only READ?

| APK (package) | Sends CAN? | What it does | Evidence |
|---|---|---|---|
| **CanDataCollect** (`com.byd.CanDataCollect`) | **READ ONLY** | Subscribes to vehicle data via BYDAuto listeners, desensitizes/encrypts (AES), uploads to a server over HTTP(S). No device write found. | Uses `registerListener` on `BYDAutoPowerDevice`/`BYDAutoBigDataDevice` (IDs `0x99000037`, `0x99000003`, `0x99000020`) and `BYDAutoSettingDevice.get(...)`. **Zero** `Device.set(new int[]{…})` writes. Perms: `BYDAUTO_POWER_GET`, `BYDAUTO_BODYWORK_COMMON` (both read-class). |
| **BydDevelopmentTools** (`com.byd.byddevelopmenttools`) | **SENDS — but UDS/OBD, not raw cluster CAN** | Dev hub; contains a **`DiagnoseManager`** that sends UDS diagnostic frames to ECUs, addressed by CAN request/receive ID. Also launches `ClusterDebug`. | `sources/a/a/a/l0/a.java`: `BYDAutoOtaDevice.set(new int[]{0xAA000140}, eventValue)` sends; `BYDAutoSettingDevice.set({SETTING_SECRETOBD_SENT_MONITOR_TABLE_SET}, …)` configures the MCU receive filter; responses via OTA listener `0x99000140`. Perm: app-private `…permission.ROLLBENCH_MODE` (bench/dev gate) + BYDAuto device perms. |
| **BydHealthDiagnostic** (`com.byd.diagnosticinfo`) | **READ ONLY** | DTC lookup/browser. Reads VIN from `BYDAutoBodyworkDevice`, loads a **local DTC database**, lets you search fault codes by module/state. No CAN/UDS send. | `DiagnosticSecretCodeActivity.java` uses `BYDAutoBodyworkDevice.getInstance().getRealAutoVIN()`; all other data from an in-app list/db. Perms: only `INTERNET`, storage. |

**Key takeaway:** the only *sender* is BydDevelopmentTools, and it sends **UDS
(ISO-14229) diagnostic** traffic through the MCU's "secret OBD" channel
(`0xAA000140`), **addressed to ECUs by diagnostic CAN ID** — it is *not* a
free-form "put arbitrary data frames on the bus for the cluster" tool.

### UDS frame format (from `DiagnoseManager`, `l0/a.java` method `c()`)
```
[checksum_hi, checksum_lo,          # sum of payload bytes
 total_packets, packet_num,
 data_len,
 0x00, 0x03, 0xE8,                  # header (0x03E8 = 1000)
 0x00, 0x01,
 requestId_hi, requestId_lo,        # sender CAN ID
 0x01,
 receiveId_hi, receiveId_lo,        # target CAN ID
 ...payload (UDS SIDs, e.g. 10 03 session, 3E tester-present)... ]
```

### Diagnostic CAN IDs confirmed in BydDevelopmentTools
| Target domain | Request ID | Receive ID | Source |
|---|---|---|---|
| Left body/comfort | `0x720` (1824) | `0x728` (1832) | `l0/b.java` |
| Right body/comfort | `0x747` (1863) | `0x74F` (1871) | `l0/b.java` |
| IPB (parking brake) | `0x782` (1922) | `0x78A` (1930) | `k0/b.java` |

These are **UDS diagnostic endpoints** for *body/comfort/parking-brake* ECUs —
**none is the instrument cluster**, and these are diagnostic (0x7xx) IDs, not the
normal-operation broadcast IDs the cluster reads for speed/gauges/telltales.

### CAN domains (networks) named in firmware docs
Smart Entry (智能进入网), Body (车身网), Energy (能量网), Chassis (底盘网),
ADAS (ADAS网), Body 2 (车身网2). The cluster physically lives on one of these
(most likely the body network), but **no artifact maps the cluster to a specific
network or arbitration ID.**

---

## 3. The cluster's CAN identity

- The cluster is a **separate Qt-based OS** behind the wheel. In the firmware's
  intended (dual-OS) design, the IVI talks to it over the **AutoContainer /
  fission bridge** — which on this single-OS car is a dead stub
  (`"no AutoContainerNative"`). That is the *supported* control path and it is
  blocked.
- For normal gauges, the cluster is fed by the **MCU over CAN** (speed, SOC,
  telltales). The IDs for those frames are **not in any APK** — the Android side
  only ever speaks in **abstract BYDAuto "feature IDs"** (e.g. instrument
  `0x4A50B0xx`; the task's `0x43FA1008`/`0x43FB1008`/`0x43FC_010`/`0x1F2A1008` for
  road/music/call/lyrics). The **MCU firmware** translates feature IDs ↔ raw CAN.
- **No firmware artifact in this set maps a cluster feature ID to a raw CAN
  arbitration ID.** That translation table is inside the MCU and is not readable
  from here. So the cluster's exact CAN frame IDs are **UNKNOWN**.
- The numbered protobufs in `DiCarServer_extracted/assets/` (`100F`, `128_2/3`,
  `215_1`, `251_1`, `420_1` — filenames resemble hex CAN IDs `0x100F`, `0x128`,
  `0x215`, `0x251`, `0x420`) decode as **raw protobuf with field *names*
  stripped** — only numeric field tags and values remain (verified with
  `protoc --decode_raw`). They look like per-ID calibration/data blobs but **yield
  no signal names**, so they cannot be used to identify cluster-display signals.

**Net:** the cluster's bus and its frame IDs cannot be pinned down from these
artifacts. We know *that* it is CAN-fed by the MCU; we do **not** know *which
IDs*.

---

## 4. Verdict — is direct-CAN-to-cluster plausible on this car?

**Short answer: no, not as a practical route, and not safely.**

- **Reachable plumbing, yes:** `com.byd.cluster.spi` → `ClusterDebug` (holds
  `BYDAUTO_TEST_SET`) → `BYDAutoTestDevice.set(0xAA00020F, rawFrame)` can push
  bytes toward the MCU without root — *if* ClusterDebug is present and its service
  is started. (Entry point is referenced on-firmware; UNCONFIRMED here.)
- **Two blockers stop it from reaching the cluster:**
  1. **Unknown target frames.** `0xAA00020F` wants a **raw CAN frame
     (arbitration ID + data)**. The cluster's IDs and payload layout are MCU-side
     and **absent from all APKs** — so even with the pipe open there is nothing
     correct to put in it. This is the decisive gap.
  2. **MCU filtering.** The "down" direction implies actuation, but firmware notes
     state the MCU **likely filters simulated frames for safety-critical signals**,
     and that cloud-originated commands are trusted while locally-originated
     software commands are rejected (deliberate security design). The cluster's
     safety telltales/speed are exactly the class most likely filtered.

- **The supported alternatives are already shown blocked on single-OS:**
  AutoContainer bridge (stub), `BYDAutoInstrumentDevice` (needs
  `BYDAUTO_INSTRUMENT_*` perms shell lacks), BYDAutoManager SET on instrument
  features (returns `MCU_FAILED`/timeout).

**Realistic path, if one insisted on pursuing it (research only, bench not car):**
1. Obtain the **MCU firmware** (factory image for the 13.1.32 platform) and
   reverse the feature-ID ↔ raw-CAN translation + the simulate-down filter in
   Ghidra — this is where the cluster CAN IDs actually live.
2. Separately, sniff a real cluster CAN bus (hardware tap) to learn its broadcast
   IDs empirically. (Out of scope here; involves the physical car.)
3. Only then would `TEST_SIMULATE_DOWN_SET` have a correct frame to carry — and
   it would still have to survive MCU filtering.

**Still unknown (firmware cannot answer):**
- Which network/arbitration IDs the cluster listens on for display content.
- Whether `0xAA00020F` frames are actually re-broadcast to the cluster at all vs.
  looped back / dropped.
- The exact raw frame byte layout `TEST_SIMULATE_DOWN_SET` expects.
- Whether `ClusterDebug` + `ClusterDebugService` run/behave on this single-OS
  build (the related AutoContainer cluster commands are all stubbed out).

---

## 5. RISK — read before any live experiment

Raw CAN injection is **not a casual experiment**. The whole point of a direct-CAN
approach is to emit frames that other ECUs treat as genuine, which is exactly what
makes it dangerous:

- **Safety-critical signals share the bus.** Speed, SOC, warning lights/telltales,
  and braking-adjacent ECUs (note the **IPB / parking-brake** diagnostic endpoint
  `0x782/0x78A` found in the dev tools) ride the same networks. A malformed,
  mis-addressed, or high-rate injected frame can **corrupt or mask a real warning**,
  or spoof a false reading on the cluster the driver then trusts.
- **Bus disruption.** Flooding or ID collisions can cause **bus-off / arbitration
  problems**, dropped frames, or ECUs latching fault states — potentially setting
  DTCs or degrading real functions while driving.
- **The dev tool literally includes a "stress test" the hack docs flag "DO NOT
  USE!"** (ClusterDebug cmd 41). Treat anything in this class the same way.
- **You would be guessing.** Because the correct cluster IDs/layout are unknown
  (Section 3), any attempt is injecting **unknown bytes at unknown targets** — the
  worst possible combination on a live vehicle.
- **Unknown, possibly persistent side effects.** Simulated frames may be latched or
  logged by the MCU; effects on charging, drive, or safety systems cannot be
  predicted from firmware.

**Recommendation:** do **not** inject CAN on a car that will be driven. If this is
ever pursued, it belongs on a **bench/rolling-road with the drivetrain safed**, by
someone who has first reverse-engineered the MCU translation + filter, with a CAN
analyzer to observe rather than actuate. For simply *displaying custom content* on
the cluster, direct CAN is the **highest-risk, lowest-confidence** option — the
cluster is deliberately walled off on this single-OS Dolphin, and the firmware
gives no safe handle to it.

---

## Evidence index (local artifacts)

- `hackdoc/docs/driver-display.md` — injection path, ClusterDebug cmd table,
  AutoContainer stub, single-OS blocks, the "WORKS!" claim (logcat-only).
- `hackdoc/docs/light-control.md` — the sober injection analysis: raw-frame
  requirement, proprietary IDs, MCU filtering, cloud-vs-local trust model.
- `canjadx/CanDataCollect/` — read-only collector (listeners + HTTPS upload).
- `canjadx/BydDevelopmentTools/sources/a/a/a/l0/a.java`,`l0/b.java`,`k0/b.java`,
  `f0.java` — UDS `DiagnoseManager` (`0xAA000140`), diagnostic CAN IDs, launches
  ClusterDebug.
- `canjadx/BydHealthDiagnostic/sources/com/byd/diagnosticinfo/` — read-only DTC
  lookup.
- `hackdoc/data/apks/DiCarServer_extracted/assets/{100F,128_2,128_3,215_1,251_1,420_1}.proto`
  — field-name-stripped protobuf blobs (decoded raw; no signal names recoverable).
