# MesNet protocol specification

**Version 1.0 · 6 December 2026**
Author: IA5KRO Alessandro (ia5kro@elbanet.org)
Reference implementation: HAM Radio Control 2.1.20 (https://sourceforge.net/projects/hamradio-control/)

This document describes the **on-air protocol** of MesNet, an experimental amateur-radio digital mode for keyboard chat, group messages and small file transfers with delivery confirmation. It is the normative reference for other implementations. The HAM Radio Control technical manual describes the program as a whole (user interface, Android app bridge, logging); when the two disagree on the on-air protocol, this document wins.

The key words MUST, SHOULD and MAY are used as in RFC 2119.

---

## 1. Overview

- MesNet frames are **standard AX.25 UI frames** in HDLC framing. A MesNet frame is recognised by the first byte of the information field, **0x1E**.
- Two standard speeds: **1200 Bd AFSK** for FM (VHF/UHF, 10 m FM) and **300 Bd AFSK** for SSB (HF, USB-D/LSB-D).
- Optional extras: AFSK at 150, 600 and 2400 Bd, and three "robust" 4-FSK profiles with FEC (62.5, 150, 300 Bd). An implementation MAY support only the two standard AFSK speeds (for example with a KISS TNC); see section 9.
- The mode name for reporting (e.g. PSK Reporter) is **MESNET**, whatever the speed.

## 2. Physical layer

### 2.1 AFSK (all implementations)

| Speed | Mark / space tones | Audio centre | Typical use |
|---|---|---|---|
| **1200 Bd** | 1200 / 2200 Hz | 1700 Hz | FM-D (VHF/UHF, 10 m) — standard |
| **300 Bd** | 1600 / 1800 Hz | 1700 Hz | USB-D / LSB-D (HF) — standard |
| 150 Bd | 1600 / 1800 Hz | 1700 Hz | weak HF signals (optional) |
| 600 Bd | 1500 / 1900 Hz | 1700 Hz | faster HF (optional) |
| 2400 Bd | 1200 / 2400 Hz | 1800 Hz | faster FM-D, experimental (optional) |

- Continuous-phase AFSK, NRZI line coding: a **0** bit toggles the tone, a **1** bit keeps it.
- Bits are sent least significant bit first, with HDLC bit stuffing (a 0 inserted after five consecutive 1s).
- Preamble (TXDELAY): HDLC flags (0x7E) for **300 ms at 1200 Bd** and **500 ms at 300 Bd** (at least 8 flags). The reference implementation allows doubling it ("long preamble").
- Envelope: 4 ms ramp at start and end, constant amplitude.
- On SSB, tones are referenced to the suppressed carrier: the signal centre is dial + 1700 Hz in USB-D (dial − 1700 Hz in LSB-D). Frequencies are quoted as **dial frequencies** (e.g. 7.043 MHz USB-D).

**Multi-frame transmissions.** One transmission MAY carry up to **8 frames**: one preamble, then the frames separated by **two flags**, then **two closing flags**. Receivers MUST accept frames that arrive in the same transmission.

### 2.2 Robust 4-FSK profiles (optional)

The same AX.25 frame (including its FCS) can be carried by a 4-FSK physical layer with FEC. Supporting these profiles is OPTIONAL.

| Profile id | Symbol rate | Tones (spacing = symbol rate) | Approx. threshold (SNR in 2500 Hz) |
|---|---|---|---|
| 62 | 62.5 Bd | 1593.75 – 1781.25 Hz | −10 dB |
| 151 | 150 Bd | 1500 – 1950 Hz | −6 dB |
| 301 | 300 Bd | 1350 – 2250 Hz | −3 dB |

Common to all profiles:
- convolutional code K=7, r=1/2, generators 171/133 (octal), 6 tail bits; soft-decision Viterbi decoding;
- interleaver: coded bit i moves to (i·p) mod n, with p the first of 37, 41, 43, 47, 53, 59 that is coprime with n;
- 2 coded bits per symbol, Gray coded (00→0, 01→1, 11→2, 10→3);
- burst: 8 lead-in symbols (alternating tones 0/3), 16-symbol sync pattern `0,1,3,2,1,0,2,3,3,2,0,1,2,3,1,0`, header of 22 symbols carrying [L, L XOR 0xA5] (frame length, coded separately), then 8·L + 6 data symbols;
- several frames in one transmission are separated by two tone-0 symbols;
- a frame is accepted only if the AX.25 FCS is correct.

The reference implementation also combines the soft bits of unreadable repetitions (soft combining); this is a receiver technique and does not change the signal.

## 3. Link layer (AX.25 UI)

| Field | Size | Content |
|---|---|---|
| Destination | 7 bytes | Recipient callsign-SSID, **CQ**, or a group name (up to 6 characters, e.g. `HAM`); AX.25 shifted encoding |
| Source | 7 bytes | Sender callsign-SSID |
| Digipeater | 0 or 7 bytes | Optional, **at most one**; H bit 0 = not yet repeated (section 7) |
| Control | 1 byte | 0x03 (UI) |
| PID | 1 byte | 0xF0 (no layer 3) |
| Information | 2–256 bytes | **0x1E** + type byte + payload (section 4) |
| FCS | 2 bytes | CRC-16/X.25 (CCITT, reflected), low byte first |

The last address field has the extension bit set, as in AX.25. Frames whose information field does not start with 0x1E are not MesNet frames (they can be APRS or other packet traffic) and MUST be ignored by the MesNet layer.

Callsigns are compared on the **base callsign** (without SSID) when deciding whether a frame is for this station.

## 4. MesNet payload

The information field is: `0x1E`, one ASCII **type byte**, then the payload. Multi-byte integers are **big-endian**. Text is **UTF-8**.

| Type | Byte | Payload | Purpose |
|---|---|---|---|
| Message | `M` (0x4D) | id (1) · flags (1) · text | Chat text. flags bit 0 = raw DEFLATE compressed, bit 1 = ACK requested |
| Acknowledge | `A` (0x41) | id (1) · [report (1)] · [flags (1)] | Confirms message *id* from the station in the destination field |
| File request | `Q` (0x51) | file id (1) · blocks (2) · size (4) · flags (1) · name · 0x00 · MIME type | Asks the recipient to accept a file |
| File reply | `R` (0x52) | file id (1) · code (1) | 0 = declined, 1 = accepted, 2 = request received, waiting for the operator |
| File header | `F` (0x46) | same layout as `Q` | Announces the file at the start of the transfer; flags bit 0 = compressed, bit 1 = block report requested |
| File block | `D` (0x44) | file id (1) · block index (2) · data | One block (up to 200 bytes) |
| Block report | `K` (0x4B) | file id (1) · blocks (2) · bitmap | Bit i set = block i received (bit 0 of the first bitmap byte is block 0) |
| Cancel | `X` (0x58) | file id (1) · [code (1)] | Without code (or code 0): the sender cancelled the transfer. Code 1: the receiver cancelled it |
| Presence | `P` (0x50) | text | To CQ: locator and a short free text, e.g. `JN52CT QRV MesNet` |

### 4.1 Message (M)

- *id* is an 8-bit counter per sender.
- Compression is **raw DEFLATE (RFC 1951)**, used only when it makes the payload smaller.
- A text message MUST fit in one frame (about 250 bytes after compression); longer content is sent as a file.
- Bits 2–7 of *flags* are reserved: senders MUST send them as 0, receivers MUST ignore them.

### 4.2 Acknowledge (A)

Valid lengths of the payload after the type byte: **1, 2 or 3 bytes**. Receivers MUST accept all three.

| Byte | Meaning |
|---|---|
| id | The id of the confirmed message |
| report (optional) | Signed byte: SNR in dB (2500 Hz reference, −30…+40) at which the acknowledging station received the message. Omit it when no measurement is available (there is no "unknown" value: 0 means 0 dB) |
| flags (optional, needs report) | Bit 0 = "this station decodes the robust profiles 151 and 301". Other bits reserved (send 0, ignore on receive) |

An implementation that does not decode the robust profiles MUST NOT set flags bit 0.

### 4.3 Presence (P)

Sent to CQ. Receivers take the first Maidenhead locator found in the text (4 or 6 characters) as the station's locator. The reference implementation also sends a P frame automatically at most every 10 minutes, and soon after hearing a new station whose locator it does not know.

### 4.4 Text conventions (not part of the framing)

These are plain text and are readable by any program:
- **Emoji codes**: emoji are not sent as UTF-8 multibyte characters but as short ASCII codes, which receivers MAY show as emoji (Appendix A).
- **Position**: `📍 LOC lat,lon` (5 decimals, WGS-84), e.g. `📍 JN52CT 42.81234,10.31234` (on air the pin emoji is sent as `:pin:`).
- **Mentions**: `@CALL` in a CQ or group message.
- **Presence beacon**: a text message to CQ `📶 QRV de <CALL>` (sent as `:signal: QRV de <CALL>`).
- **Radiogram**: first line `RADIOGRAM NR n PREC EMERGENCY|PRIORITY|WELFARE|ROUTINE`, then lines `FROM:`, `PLACE:`, `DATE:` (UTC, `YYYY-MM-DD HHMMZ`), `TO:`, `TEXT:`, `SIG:`.

## 5. Protocol behaviour

### 5.1 Direct messages

- The sender sets flags bit 1 (ACK requested) and waits.
- The recipient answers automatically with an `A` frame with the same id. The ACK is sent **even for a duplicate**, before the duplicate check.
- Without an answer the message is repeated: timeout about 7–9 s at 1200 Bd and 14–16 s at 300 Bd, with a random part to avoid collisions. The reference implementation sends attempts 2 and 3 after the timeout, then waits until the station is heard again and gives up after attempt 5. A retry keeps the **same id**.
- Duplicates (same sender, id and text) received within **10 minutes** are not shown again.

### 5.2 Group messages

Messages to **CQ** or to a **group name** never request an ACK (flags bit 1 = 0). CQ is shown by everyone; a group message by the stations that belong to that group.

### 5.3 File transfer

Files are sent only to a single callsign. Maximum size 64 KB after compression.

1. **Request.** The sender transmits `Q`. The recipient answers at once with `R` code 2 (request received); the operator then accepts (`R` code 1) or declines (`R` code 0). The request is repeated up to 3 times until any `R` arrives and expires after 5 minutes without a decision. `F`/`D` frames of a file that was not accepted MUST be ignored.
2. **Transfer.** After code 1 the sender transmits `F` and the first blocks. Block size: 200 bytes on AFSK; 64 bytes (profile 62), 128 bytes (151) and 200 bytes (301) on the robust profiles. Blocks per transmission (at most): 1 robust 62, 2 at 150 Bd, 4 at 300 Bd, 6 at 600 Bd, 8 at 1200/2400 Bd.
3. **Block report.** The recipient answers with `K` (bitmap of the blocks it holds) after the channel has been quiet for 2.5 s (4.5 s while the longest possible burst could still be running).
4. **Stop-and-wait.** The sender sends the next transmission only after a `K`; the header is repeated until the first `K`. A round without new confirmed blocks halves the burst. The transfer is complete when the bitmap is full, and is abandoned after 6 consecutive rounds without any `K` or 15 rounds without progress; an `X` frame informs the other station.
5. Either side MAY cancel at any time with `X` (section 4).

An implementation that does not support files SHOULD answer a `Q` with `R` code 0.

### 5.4 Channel access

Before transmitting, a station listens. The channel is busy only when MesNet or packet traffic is recognised (a valid frame in the last 600 ms, DCD within a burst that contained a valid frame, an HDLC preamble, or a robust-mode sync/header). Noise and voice do not block transmission.

- A station that hears a frame asking another station for an answer (`M` with ACK requested, `Q`, `F`, `D`) holds off for 1.5 s (3.5 s after `F`/`D`, doubled in robust mode).
- `A` and `K` frames have priority and are sent 150–350 ms after the channel becomes free.
- Other traffic uses a slotted random backoff: k uniform in [0, CW−1] slots of free channel; slot 450 ms at 300 Bd, 700 ms at 150 Bd, 350 ms at 600 Bd, 250 ms at 1200/2400 Bd, 1.5 s robust. CW = min(16, max(2, N+1)), N = stations heard in the last 10 minutes; doubled after every unacknowledged direct message (up to ×4, at most 32), reset after an ACK.

These values describe the reference implementation; other implementations SHOULD use similar values so that stations share the channel fairly.

## 6. Speeds and adaptive speed

Receivers SHOULD decode all the speeds they support at the same time, so no receiver setting is needed.

The reference implementation can choose the speed per correspondent on SSB ("adaptive speed"): ladder 62 → 150 → 300 Bd (or 62 → 151 → 301 with stations that announced the robust capability in the `A` flags). With adaptive speed on, it starts at **62 (robust)** for a station not heard in the last hour, and sends **CQ/group messages at 62**. A station that receives a frame addressed to it at a lower speed adopts that speed for the reply. In FM the speed stays at 1200 Bd.

## 7. Digipeater

A frame MAY carry **one** digipeater address after the source. A station with digipeating enabled that receives a frame whose first unrepeated path entry is its own callsign retransmits it unchanged, with the H bit of that entry set, at the same speed. Each frame is repeated once (duplicates ignored for 60 s). CQ and group messages are never digipeated.

Route learning in the reference implementation: replies to a station whose frame arrived through a digipeater go through the same digipeater for 30 minutes; a frame heard directly clears the route. Since HAM Radio Control 2.1.20, a direct message that gets no ACK is resent once through the most recent digipeater that was heard repeating that station (validity 30 minutes).

## 8. Logging and reporting (informative)

MESNET is not yet in the ADIF mode lists. A request to add MESNET as a submode of PKT has been submitted to the ADIF Developers Group. Until it is approved, the reference implementation logs MesNet contacts as `MODE=PKT` without `SUBMODE`, with "MesNet" in `COMMENT`, and the report sent / received taken from the local SNR and from the `A` frame report byte. PSK Reporter already accepts the mode name `MESNET`.

## 9. Compatibility profile for KISS TNC implementations

An implementation without the MesNet modem (e.g. using a KISS TNC):
- MUST support 1200 Bd (FM) and/or 300 Bd (SSB) AFSK with the framing above;
- MUST accept `A` frames of 1, 2 or 3 payload bytes and MUST NOT set `A` flags bit 0;
- SHOULD answer `Q` with `R` code 0 if it does not support files;
- MUST ignore unknown type bytes, reserved flag bits and extra trailing bytes.

**Note for HF:** with adaptive speed on, the reference implementation may transmit at 150 Bd or in the robust profiles, which a KISS TNC cannot decode, and sends CQ/group messages at 62. HAM Radio Control users working such stations on SSB SHOULD fix the speed at 300 Bd (per chat, or by turning adaptive speed off for CQ and groups). FM is not affected.

## 10. Versioning

- This specification has its own version number **MAJOR.MINOR**, independent of the program version.
- **MINOR** changes are backward compatible: new optional types, new optional trailing bytes, new flag bits whose default 0 keeps the old meaning.
- **MAJOR** changes would break compatibility; none is planned.
- To stay compatible with future minor versions, receivers MUST ignore unknown type bytes, reserved flag bits and extra bytes at the end of a payload, and senders MUST send reserved bits as 0.
- Every change is listed in `CHANGELOG.md` with the HAM Radio Control version that introduced it.

## 11. Licence and disclaimer

This specification is © 2026 IA5KRO Alessandro and is released under the **Creative Commons Attribution 4.0 International licence (CC BY 4.0)**: anyone may implement it, in free or commercial software under any licence, with credit to "MesNet by IA5KRO Alessandro". The HAM Radio Control source code remains under the GNU GPL v3; implementing this specification does not require using that code.

The specification is provided "as is", without warranty of any kind. MesNet is an experimental mode. Operators are responsible for using it in accordance with their licence and national regulations (bands, segments, identification, unattended operation). Independent implementations are not developed or endorsed by the author, and their compatibility with HAM Radio Control is not guaranteed.

---

## Appendix A — Emoji codes

Long codes (`:name:`) are recognised anywhere in the text; short codes (`:)`, `<3`, …) only as separate words.

| Emoji | Code | Emoji | Code | Emoji | Code | Emoji | Code |
|---|---|---|---|---|---|---|---|
| 🙂 | `:)` | 😀 | `:D` | 😉 | `;)` | 😛 | `:P` |
| 🙁 | `:(` | 😮 | `:O` | 😢 | `:'(` | 😂 | `:lol:` |
| 🤣 | `:rofl:` | 😊 | `:blush:` | 😍 | `:love:` | 🥰 | `:adore:` |
| 😘 | `:kiss:` | 😇 | `:angel:` | 😎 | `:cool:` | 🤩 | `:wow:` |
| 🥳 | `:party:` | 🤗 | `:hug:` | 🤔 | `:think:` | 😅 | `:sweat:` |
| 😬 | `:oops:` | 🙄 | `:eyes:` | 😜 | `:crazy:` | 😋 | `:yum:` |
| 🤓 | `:nerd:` | 😴 | `:zzz:` | 😱 | `:omg:` | 🥶 | `:cold:` |
| 🥵 | `:hot:` | 🤧 | `:sneeze:` | 😷 | `:mask:` | 🤠 | `:cowboy:` |
| 👍 | `:+1:` | 👎 | `:-1:` | 👏 | `:clap:` | 🙏 | `:pray:` |
| 👋 | `:wave:` | 🤝 | `:shake:` | ✌️ | `:v:` | 👌 | `:ok:` |
| 💪 | `:strong:` | 🤞 | `:luck:` | 🙌 | `:yay:` | ☝️ | `:one:` |
| 👀 | `:look:` | 👂 | `:ear:` | ❤️ | `<3` | 🧡 | `:orange:` |
| 💛 | `:yellow:` | 💚 | `:green:` | 💙 | `:blue:` | 💜 | `:purple:` |
| 💕 | `:hearts:` | ⭐ | `:star:` | ✨ | `:sparkle:` | 🔥 | `:fire:` |
| 🎉 | `:tada:` | 🎂 | `:cake:` | 🎁 | `:gift:` | 🏆 | `:cup:` |
| 💯 | `:100:` | 🎵 | `:music:` | 📻 | `:radio:` | 📡 | `:ant:` |
| 🎙️ | `:mic:` | 🎧 | `:phones:` | 🔊 | `:loud:` | 📶 | `:signal:` |
| ⚡ | `:zap:` | 🔋 | `:batt:` | 💻 | `:pc:` | 📱 | `:phone:` |
| 🗺️ | `:map:` | 🧭 | `:compass:` | 📍 | `:pin:` | 🌍 | `:world:` |
| ✉️ | `:mail:` | ⏰ | `:clock:` | ☕ | `:coffee:` | 🍕 | `:pizza:` |
| 🍺 | `:beer:` | 🍷 | `:wine:` | 🚗 | `:car:` | ✈️ | `:plane:` |
| 🏠 | `:home:` | ⛵ | `:boat:` | ☀️ | `:sun:` | ⛅ | `:cloud:` |
| 🌧️ | `:rain:` | ⛈️ | `:storm:` | ❄️ | `:snow:` | 🌈 | `:rainbow:` |
| 🌙 | `:moon:` | 🌊 | `:sea:` | 🏝️ | `:island:` | ⛰️ | `:mount:` |
| 🌲 | `:tree:` | 🌸 | `:flower:` | 🐶 | `:dog:` | 🐱 | `:cat:` |
| 🐟 | `:fish:` | 🐦 | `:bird:` | ✅ | `:yes:` | ❌ | `:no:` |
| ❓ | `:?:` | ❗ | `:!:` | ⚠️ | `:warn:` | 🆘 | `:sos:` |
| 🔝 | `:top:` | 👉 | `:right:` | 👈 | `:left:` | 🔜 | `:soon:` |

## Appendix B — Example frame

`M` from IA5KRO to OK1SIM, id 17, ACK requested, text "Hello…" (bytes before the HDLC flags, FCS included; the full frames are in `recordings/frames.json`):

```
9e 96 62 a6 92 9a e0   destination OK1SIM (shifted), SSID byte
92 82 6a 96 a4 9e 61   source IA5KRO, last-address bit set
03 f0                  control UI, PID
1e 4d 11 02            MesNet marker, type M, id 17, flags 2 (ACK requested)
48 65 6c 6c 6f ...     "Hello Michal, this is a MesNet test from Elba. 73!"
.. ..                  FCS (CRC-16/X.25, low byte first)
```
