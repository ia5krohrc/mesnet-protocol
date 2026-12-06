# MesNet test recordings

WAV files, 48 kHz, 16-bit, mono, with 0.5 s of silence before and after. They were generated with the transmit code of HAM Radio Control 2.1.20 (same functions used on air) and checked by decoding them with its receive code. They contain no noise: add your own noise or play them through a radio to test weaker signals.

Callsigns: IA5KRO (sender), OK1SIM (recipient). Each name ends with the speed: `_1200Bd` (FM-D) or `_300Bd` (USB-D/LSB-D, tones 1600/1800 Hz).

| File | Content |
|---|---|
| 01_private_message | `M` to OK1SIM, id 17, ACK requested, plain text |
| 02_private_message_deflate | `M` to OK1SIM, id 18, ACK requested, raw DEFLATE compressed (flags 3) |
| 03_ack_4_bytes | `A` to OK1SIM, id 42, report +7 dB, flags 1 (HAM Radio Control 2.1 format) |
| 04_ack_2_bytes | `A` to OK1SIM, id 42, short form without report |
| 05_cq_message | `M` to CQ, id 19, no ACK, text with emoji codes `:) <3 :+1:` |
| 06_presence | `P` to CQ, `JN52CT QRV MesNet` |
| 07_burst_message_plus_presence | two frames in one transmission: `M` to OK1SIM (id 20) and `P` to CQ |

`frames.json` lists every frame of every file as hex bytes (AX.25 frame including FCS, without HDLC flags) with a description.
