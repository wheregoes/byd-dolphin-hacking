# Cluster custom-text channels (firmware-derived, UNCONFIRMED on the car)

> **Status: firmware-derived only.** Everything below is read out of the decompiled
> `DiCarServer` APK (jadx) plus the `BYDAuto*` framework stubs. **Nothing here proves the
> driver cluster actually renders any of it.** A method or feature-id existing is not render
> evidence. Treat every "odds" note as a guess. Confirm only on the car, parked, in P,
> display-only, auto-clear.
>
> Source APK: `hackdoc/data/apks/DiCarServer_extracted/classes.dex`. It is the only decompiled
> APK on disk; it registers the mappers but does **not itself call** the `send*` methods, so the
> byte/layout **encoding of every text payload is unknown** (the real callers are AmapService /
> the dialer, not in this dex).
>
> Feature-id note: `BYDAutoFeatureIds.Instrument.*` is a **stub (all values 0)** in this dump.
> The authoritative numeric id on a real device comes from that class by reflection; the hex
> strings below are the documented ids from `Instrument.java` and are what the mapper falls back
> to. So the hex is reliable as the *name/string id*; the resolved int is **unverified**.
>
> Forbidden/excluded (never touch): `INSTRUMENT_DD_FAULT_NOTICE_*`, hi-word ranges
> `0x3D90-0x3D9F`, `0x2750/0x2870/0x2A60/0x2B00/0x2C00`. **None of the candidates below fall in
> those ranges** (checked).

---

## How a value is written

- Feature strings map through `InstrumentMapper` (domain id **3**) → `BYDAutoInstrumentDevice`.
  `transformFeatureId()` resolves the hex string to an int (reflection on `BYDAutoFeatureIds`,
  else `Integer.valueOf(hex)`).
- Generic write path (`AbsBYDAutoDevice`): `postEvent(int id, int sub, byte[] buf, Object)`
  plus `postEvent(int,int,int,Object)`, `set(int[], BYDAutoEventValue)`,
  `setMediaInfo(int,int,byte[])`. **Text is carried as the `byte[]` payload** — every text
  feature id ends in `...1008` (the "buffer" id shape).
- Convenience wrappers on `BYDAutoInstrumentDevice` that take free `String` text:
  `sendThreeLineLyrics(String,String,String)`, `sendMusicName(String)`,
  `sendMusicInfo(byte[])`, `sendNextPathName(String)`, `sendAddressInfo(int,String)`,
  `sendRadioInfo(byte[])`, `sendCallInfo(byte[])`.

### Already proven on the car (2026-12-29, see the on-car test log (see driver-display.md))
- **Call page renders, custom TEXT does NOT.** `INSTRUMENT_CALL_INFO_SET` (0x43FC1008, via
  `sendCallInfo`) never showed "HELLO" on any of the three call pages (calling / incoming /
  talking). The call screen only opens after `BYDAutoSettingDevice.setBTCallState(1..5)`.
- **Custom NUMBERS work**: the talking page shows our `sendCallTime` HH:MM:SS timer.
- So: a free-text buffer id is **not guaranteed** to render even when the host page is up.
  This is the main reason to keep odds modest for the look-alike text ids below.

---

## RANKED shortlist — NEW free-text candidates (String/byte[] payload)

All are `...1008` buffer ids on the Instrument device. All are display-only infotainment
channels (media / nav / radio), none are fault/warning channels.

### A. Worth a test (display-only, likely just need their host page faked)

| Rank | Channel | Hex id | Signed dec | Write | Payload | Needed state | Odds (guess) |
|------|---------|--------|-----------|-------|---------|--------------|--------------|
| 1 | `INSTRUMENT_THREE_LINE_LYRICS_SET` | 0x1F2A1008 | 522850312 | `sendThreeLineLyrics(a,b,c)` | 3 free text lines | media/music view active (source=BT, state=playing) | **best shot** — three arbitrary lines by design; but call-text precedent says maybe display-gated |
| 2 | `INSTRUMENT_MUSIC_INFO_SET` | 0x43FB1008 | 1140527112 | `sendMusicInfo(byte[])` / `sendMusicName(String)` | free text track/title | media view active | medium — "now playing" title |
| 3 | `INSTRUMENT_TARGET_NEXT_PATHNAME_INFO_SET` | 0x43FA1008 | 1140461576 | `sendNextPathName(String)` | free text road name | navigation open + a turn/guidance card | medium — but note AmapService arrow test (RAMA IV) showed nothing; this is a *different* direct channel, worth isolating |
| 4 | `INSTRUMENT_TARGET_NEXT_PATHNAME_INFO_OVERASEA_SET` | 0x1F7A1008 | 528093192 | generic (`sendNextPathName` likely routes domestic only) | free text road name | nav open, oversea/region variant | medium — **distinct id**; a failed domestic path-name test does NOT cover this one |
| 5 | `INSTRUMENT_RADIO_INFO_SET` | 0x43FD1008 | 1140658184 | `sendRadioInfo(byte[])` | free text station/RDS text | radio view active (`sendRadioState`) | low-medium — radio text line |

Readback to tell "rejected" from "accepted but not shown":
`getMusicInfoResult()` and `getRadioInfoResult()` return `SEND_INFO_SUCCESS=1` / `SEND_INFO_FAIL=2`;
`getRoadNameCheckState()` returns `INSTRUMENT_ROAD_NAME_CHECK_VALID=1` / `INVALID=2`. Use these
after each send: SUCCESS/VALID + nothing on screen = accepted but not rendered (same failure mode
as the call text).

### B. Needs a specific state / driving condition (free text, but host context is harder)

| Channel | Hex id | Signed dec | Write | Payload | Needed state | Odds |
|---------|--------|-----------|-------|---------|--------------|------|
| `INSTRUMENT_TARGET_HOME_ADDRESS_INFO_SET` | 0x43FE1008 | 1140723720 | `sendAddressInfo(TARGET_HOME=1, String)` | free text address | nav destination "go home" context | low — may only paint inside a nav destination card |
| `INSTRUMENT_TARGET_COMPANY_ADDRESS_INFO_SET` | 0x43FF1008 | 1140789256 | `sendAddressInfo(TARGET_COMPANY=2, String)` | free text address | nav "go to company" context | low |
| `INSTRUMENT_RADIO_CHANNEL_INFO_VALUE_UNIT_SET` | 0x43F41008 | 1140068360 | generic byte[] | text+unit | radio view | low |

### C. Demote — NOT the driver cluster (other screens)

- `INSTRUMENT_FSE_MUSIC_INFO_SET` 0x19BB1008, `INSTRUMENT_FSE_RADIO_INFO_SET` 0x19BD1008 — **FSE =
  front/second entertainment (passenger) screen**, not the driver cluster. (Siblings:
  `FSE_MUSIC_SOURCE/STATE/PLAYBACK`.)
- `AUDIO_ARMREST_SCREEN_SINGER_NAME_SET` 0x43F91008 — **armrest screen**, not the cluster.
- `INSTRUMENT_CALL_INFO_SET` 0x43FC1008 — **already tested, does not render text** (plus
  `INSTRUMENT_CALL_INFO_C2..CB` 0x43FCx010 appear to be chunked call-name fragments).

---

## ENUM-ONLY channels (prebuilt phrases / codes — cannot carry a chosen word)

These select a fixed phrase or draw an indicator; the payload is an int code, not text.

| Channel | Hex id | Signed dec | Write | Phrase/code set |
|---------|--------|-----------|-------|-----------------|
| `INSTRUMENT_2IN1_ACC_TEXT_PROMPT` | 0x23500010 | 592445456 | enum; `get2in1AccTextPrompt()` returns int | `PROMPT_*`: ACC_OPEN=1, ACC_CANCEL=2, ACC_ACTIVE=3, ACC_NOT_ACTIVE=4, FASTEN_DRIVER_SEAT_BELT=5, CONFIRM_DOOR_IS_CLOSED=6, CONFIRM_GEAR_IS_D=7, RELEASE_EPB=8, OPEN_EPB=9 |
| `INSTRUMENT_POWER_ON_ERROR_INFO` | 0x4340001C | 1128267804 | enum (status/warn — avoid) | `POWER_ON_ERROR_*` 1..11 (IG1 power err, prohibit starting, gear/brake signal errs, no key, …) |
| `INSTRUMENT_POWER_OFF_ERROR_INFO` | 0x43400020 | 1128267808 | enum (status/warn — avoid) | `POWER_OFF_ERROR_*` 1..6 (speed signal err, wrong gear, speed>5km/h, no 3G, …) |
| `INSTRUMENT_POWER_OFF_UI_PROMPT` | 0x4A401012 | 1245712402 | enum, **no `_SET`** → may be a *report from* the cluster, not a command to it | codes unknown |
| DD text line: `getTextInfo()` (int) + `INSTRUMENT_DD_TEXT_COLOR` 0x26100028 (638582824), `getTextColor()` → `TEXT_COLOR_WHITE/YELLOW/RED` | — | — | read-only here | **Looks like the DD fault-notice family** — the "text" is an enum-selected prebuilt phrase + a color. Excluded as fault-adjacent. |
| `FuncNotice` subsystem: `BYDAutoFuncNoticeDevice.setFuncNotice(int)` | — | — | enum | `FUNC_*`: BACK=0, NAVI=1, MEDIA=2, PANORAMA=3, PHONE_LINK=4, PHONE=5, SETTING=6, STATUSBAR=7, APP_MENU=8, 3RD_APP=9, SCREENS=10, BL_OFF=11. **Screen-switch notice to the head unit, not cluster text.** |

### The three `0x40C0B01x` "prompts" — uncertain, probably NOT writable text
- `INSTRUMENT_ACTIVE_ALERT_PROMPTS` 0x40C0B01A (1086369818)
- `INSTRUMENT_MAP_NAVIGATION_PROMPTS` 0x40C0B01C (1086369820)
- `INSTRUMENT_INTELLIGENT_DRIVING_CLASSICAL_CHINESE_PROMPTS` 0x40C0B01E (1086369822)

They have **no `_SET` suffix** and share the `0x40C0` hi-word with
`SETTING_END_SIGN_OF_METER_BOOT_ANIMATION` (a status/report). Likely **reports from the cluster
about which prompt it is showing, not commands**. "CLASSICAL_CHINESE" is probably a mistranslation
of 文言 ("display wording"), i.e. a wording/phrase selector — **hypothesis, codes unknown**. Do
**not** treat as free text; only explore if a writer and a code list turn up.

---

## Reminders (question 1) — enum/flag prompts, mostly driving-gated, routed to Setting device

- **`Reminder.java` REMINDER_\* all route to `BYDAutoSettingDevice`** (`ReminderMapper.getDevice`
  returns the Setting device), not to a reminder device. They are **flags/enums** (racing mode,
  wading mode, oil level, gear/door/seat-belt prompts, NOA, voice warnings) that trigger
  **prebuilt** cluster prompts — **no free text**, and most require a driving state (racing,
  wading, NOA active, specific gear). Not useful for a chosen word.
- **`BYDAutoReminderDevice` (domain 31) has NO `send`/`set` method** — only `getIndicatorValue()`
  and listeners. Its `RMD_*` constants are enum reminder codes, e.g. LOW_BATT=1, START_CAR=2,
  NPLEAVE_CAR=3, LPSTART_BTN=4, FST_PWD_BTN=5, KEYCLSTART_BTN=6, KEY_INCAR=7, RM_BRAKE=8,
  DOOR_OK=9, CHANGE_LOWKEY=10, STEER_START=11, ATTTION_DRIVING=12, AUTO_LIGHT_ON/OFF=13/14,
  SYS_FATIGUE_ON=15, …, BEAM_LIGHT_ON=38, HIGHT/LOW_TEMPERATURE=39/40, STOP_REMOTECTRL_DRV=41,
  LOW_SINGAL_NET=42, PM2P5_*=80..82, AC_DECREASE_WIND_LEVEL=83. **Enum only.**

## Welcome / greeting / driver-name (question 2) — none carry user text
Searched `Setting.java` for GREET/WELCOME/NICKNAME/USER_NAME/DRIVER_NAME/POWER_ON/BOOT. All hits
are **hardware/animation flags**, not a cluster text line:
- `SETTING_WELCOME_FUNCTION_PROMPT` 0x25800054 / `_SIGNAL` 0x25800052 / `_DISABLE` 0x25800066 —
  neighbours are suspension ids; **a seat/suspension "welcome" (car rises to greet), not a
  greeting message.** Enum/flag.
- Seat/diffuser/tail/light "welcome": `..._SEAT_WELCOME_FUNCTION_CONFIG`, `DIFFUSER_WELCOME_SWITCH`,
  `ELECTRIC_TAIL_WELCOME`, `SMART_WELCOME_LIGHT_STATE`, `LOCK/UNLOCK_WELCOME_MODE` — all hardware.
- Boot animation: `SETTING_END_SIGN_OF_METER_BOOT_ANIMATION` 0x40C0302E, `SET_IVI_BOOT_CARTOON_FRAME`,
  `SET_FSE_BOOT_CARTOON_FRAME` — animation frames, not text.
- Username hits (`SET_HOTSPOT_USERNAME`, `*_WIFI_USERNAME_*`) = **WiFi/hotspot SSID**, not cluster.
- `SET_POWER_OFF_REMINDER` 0x43400008 / `_SET` 0x1E00000C — unclassified; name suggests a
  power-off reminder flag (enum), not free text. Low priority.

**No greeting / welcome / driver-name free-text cluster channel found.**

## Function notices / tips (question 3)
- `FuncNotice` = enum screen-switch (see table above), not text.
- The `0x40C0B01x` prompts = probably cluster→host reports, codes unknown (see above).
- No `FUNCNOTICE`/`TIP` channel carries a chosen word.

---

## Bottom line / recommended car tests (parked, P, display-only, auto-clear)

1. **`sendThreeLineLyrics` (0x1F2A1008)** — three free lines, fake media page up first. Best shot.
2. **`sendMusicInfo`/`sendMusicName` (0x43FB1008)** — fake "now playing" title.
3. **`sendNextPathName` domestic (0x43FA1008)** AND **OVERASEA (0x1F7A1008)** separately — fake nav
   guidance card up; the two are different ids, test both.
4. **`sendRadioInfo` (0x43FD1008)** — fake radio page.
5. Lower priority: **`sendAddressInfo` home/company (0x43FE1008 / 0x43FF1008)**.

After each: read `getMusicInfoResult` / `getRadioInfoResult` (1=SUCCESS/2=FAIL) and
`getRoadNameCheckState` (1=VALID/2=INVALID) to distinguish rejected vs accepted-but-not-rendered.

Note: tests 9/10/11 in the on-car test log (see driver-display.md) already cover #1-#3 (domestic) as *planned but not
yet run*. The **OVERASEA path-name, radio info, and address info are not in the plan** — genuinely
new. Keep expectations modest: the call-text result shows a buffer id can be accepted yet never
painted when its page design has no free-text slot.
