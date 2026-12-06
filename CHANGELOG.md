# MesNet protocol — changelog

Specification versions are independent of HAM Radio Control versions. The second list records when each on-air feature appeared in the reference implementation.

## Specification

### 1.0 — 6 December 2026
- First published specification. It describes the on-air protocol as implemented in HAM Radio Control 2.1.20. No change to the signal or to the frames.
- Rules for future versions (section 10): receivers ignore unknown types, reserved flag bits and extra trailing bytes; senders send reserved bits as 0.
- Compatibility profile for KISS TNC implementations (section 9).

## History in HAM Radio Control (reference implementation)

| Version | On-air change |
|---|---|
| before 1.4 | First versions: AFSK 1200/300 Bd, AX.25 UI frames with the 0x1E marker, messages with acknowledgement, file transfer and presence |
| 1.4 | File request and reply: Q, R (codes 0/1/2), cancel X |
| 1.5 | Robust profile 62.5 Bd 4-FSK with FEC |
| 1.6 | Frequencies reported as dial frequency |
| 1.7 | `A` frame report byte (SNR in dB); stop-and-wait file transfer; soft combining of robust repetitions (receiver only) |
| 1.8.3 | HDLC preamble detection for channel access; slotted random backoff; adaptive speed on SSB (62 → 150 → 300) |
| 1.9 | One optional digipeater in the AX.25 path, route learning |
| 2.1 | Robust profiles 151 and 301; `A` frame flags byte (bit 0 = robust 151/301 supported) |
| 2.1.6 | Retry with the same message id; ACK sent before the duplicate check |
| 2.1.9 | `X` code 1 = the receiver cancelled the file transfer |
| 2.1.16 | Block report timing (2.5 s / 4.5 s of quiet); burst halving; new abandon rules |
| 2.1.18 | Adaptive speed starts at 62 after 1 h without activity; CQ/groups at 62 with adaptive speed on SSB; retries 2–3 after the timeout, give-up after attempt 5 |
| 2.1.20 | Automatic via: unacknowledged direct messages resent once through a digipeater recently heard repeating the station; radiogram text layout |
