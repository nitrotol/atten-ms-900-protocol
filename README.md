# Atten MS-900 — PC communication protocol (reverse-engineered)

Sources:
- the vendor's program `ms-900-20180523.exe` (MFC, "MS-900 Multifunction maintenance
  system") from the archive linked on the MS-900 page at electrokit.com
  (archive sha256 `582e35a7…b2a5ea`): its reply parser and the commands it builds;
- a usbmon capture of that program talking to the station from a Windows VM;
- the user manuals: English (pp. 7–11: display, panel settings, "Serial user command"
  table) and Chinese (pp. 12–15: the PC program, with a decoded `C10` reply on p. 14);
- checks against one station from Linux, 2026-12-13: every field of the `C10` reply was
  watched while settings were changed from the front panel, then every command except
  `C00`, `C6x` and `C72` was sent to it, including malformed and out-of-range ones.

"Checked" below means seen on that station; everything else comes from the manuals or
the program.

## Port

The USB socket on the back panel is an FT232R (`0403:6001`), which shows up in Linux as `/dev/ttyUSB*` (with the udev rule from [atten-ms-900-helper](https://github.com/nitrotol/atten-ms-900-helper) — `/dev/atten`).
115200 baud, 8N1, no flow control. The program raises DTR and RTS, but the station
answers without them as well. A station that is switched off does not answer at all.

## Request

```
F2 | LEN (2 bytes, big-endian) | AA | ASCII command | CRC16 (2 bytes, little-endian)
```

- `LEN` is the length of `AA` plus the command.
- CRC-16/MODBUS (poly 0xA001 reflected, init 0xFFFF) over the whole frame, starting at `F2`.
- Example: `C10` → `F2 00 04 AA 43 31 30 FC 87`.

## Commands

From the manual's "Serial user command" table (English manual p. 11), corrected with the
command strings the program builds and with what the station accepts. A parameter is
appended as digits right after the code; numeric values are exactly three digits,
zero-padded (`C51` + `350` → `C51350`, sleep 10 min → `C71010`).

| Command | Meaning | Status |
|---|---|---|
| `c?0` | help; handled by the program itself, never sent to the station | — |
| `C00` | restore factory settings | not sent |
| `C10` | read all channels | checked |
| `C11` / `C12` / `C13` | read channel 1 / 2 / 3 | checked |
| `C20` | turn all channels on | checked |
| `C21` / `C22` / `C23` | turn channel 1 / 2 / 3 on | checked: 1, 3 |
| `C24` | turn the desoldering pen (vacuum pump) on | checked |
| `C30` | turn all channels off | checked |
| `C31` / `C32` / `C33` | turn channel 1 / 2 / 3 off | checked: 1, 3 |
| `C34` | turn the desoldering pen off | checked |
| `C41` + `0`/`1` | temperature unit: `0` °C, `1` °F | checked |
| `C42` + digit | key beep: `0` on, anything else off | checked: 0, 1, 2 |
| `C51` / `C52` / `C53` + 3 digits | set temperature of channel 1 / 2 / 3, in the current unit | checked: 1, 3 |
| `C54` + 3 digits | hot-air flow of channel 3, 25–99 | checked |
| `C61` / `C62` / `C63` + 3 digits | temperature calibration offset, −50…50 °C / −90…90 °F | not sent |
| `C71` / `C72` + 3 digits | sleep timer of channel 1 / 2, 0–120 min, 0 = never | checked: `C71000` |
| `C73` + 3 digits | sleep timer of channel 3: refused (code `04`) | checked |
| `C80` + `0`/`1` | unlock / lock all channels | checked |
| `C81` / `C82` / `C83` + `0`/`1` | unlock / lock channel 1 / 2 / 3 | checked: 1 |

Notes:
- Temperature range: the station accepts 150–500 °C and refuses 149 and 501 (code `04`).
  The Chinese manual says 150–480, the program itself lets through 50–500. In °F mode the
  value is taken in °F (`C51320` sets 320 °F, about 160 °C); 600 was accepted and 149
  refused, the exact °F limits were not probed (the manual says 302–932).
- Air flow: 25 and 99 are accepted, 24 and 100 refused, although the program lets 100
  through. The English manual prints `C54` as a copy of the `C53` line ("Temperature
  value setting of Channel 3"); it is the air flow.
- Temperature and air flow can be set while the channel is off; the program only sends
  them to a channel that is on and not locked.
- **Lock is for the front panel only**: a locked channel still accepts `C5x` and `C3x`
  from the PC.
- `C73` exists in the program but the station refuses it: the hot-air channel has no
  sleep timer, it sleeps when the gun is in its stand (the Chinese manual: sleep time
  not settable).
- The limits of the sleep timer and how a negative calibration offset is encoded were not
  probed: there is no command to read the current values back, so the station's settings
  could not be restored for sure.

## Reply

```
06 | F2 | LEN (BE) | AA | 'P' + command code | data | CRC16 (LE)
```

`06` (ACK) comes before the frame. The CRC is computed the same way, from `F2`.

### Errors

A refused command gets an ACK and an `N` frame with a two-digit ASCII error code:

```
06 | F2 00 06 | AA 'N' + command code + error code | CRC16
```

| Code | Seen for | Program's message |
|---|---|---|
| `00` | unknown command (`C99`) | command undefinition |
| `02` | wrong parameter length (`C42`, `C80`, `C5132`, `C513200`, `C10x`) | command's data length error |
| `04` | value out of range (`C51149`, `C51501`, `C54100`, `C73001`) | command's data not in range |

The program also knows `01` (command's param error) and `03` (command can't execute);
they were not seen. A request of fewer than three characters (`C5`, `C1`) gets a bare
`15` (NAK) and no frame.

### Replies to commands that change something

Data: byte 0 and byte 1 as in `C10`, already showing the change, then:
- `C21`–`C23`, `C20`, `C31`–`C33`, `C30`, `C4x`, `C8x`: nothing more;
- `C24`, `C34`: byte 2 of `C10` (pen state);
- `C5x`, `C54`, `C7x`: the three parameter digits echoed as ASCII.

```
C21     → AA 'P' '2' '1' | 02 41
C24     → AA 'P' '2' '4' | 00 41 01
C51300  → AA 'P' '5' '1' | 00 41 '3' '0' '0'
```

### `C10`: 19 data bytes

```
06 F2 00 17 AA 50 31 30 | 00 41 00 00 00 00 32 | 00DC 0140 0140 0018 001C 0016 | A6 A6
```

| Byte | Meaning | Status |
|---|---|---|
| 0 | flags, see below | checked |
| 1 | tool type: low nibble channel 1, high nibble channel 2 | checked |
| 2 | bit 0: desoldering pen (vacuum pump) on | checked |
| 3, 4, 5 | run state of channel **3, 2, 1** | checked: 0, 1, 3, 4 |
| 6 | hot-air flow of channel 3, as on the display | checked |
| 7–12 | set temperatures, channel **3, 2, 1**, BE16 | checked |
| 13–18 | actual temperatures, channel **3, 2, 1**, BE16 | checked |

Byte 0:

| Bit | Set means |
|---|---|
| 0 | temperatures are in °F |
| 1, 2, 3 | channel 1, 2, 3 is on |
| 4, 5, 6 | channel 1, 2, 3 is locked |
| 7 | key beep is off |

Tool type (byte 1 nibble), as named by the program: `0` GT-Y050, `1` GT-Y130,
`2` GT-Y150, `3` GT-N100, `4` GT-X150, `5` GT-D100, `6` AP-552B, `8` NO TOOL,
anything else unknown. Seen on the station: `1` GT-Y130 and `4` GT-X150 as plugged in,
and `F` on a channel with nothing plugged in, while the display showed NO TOOL (so `F`,
not `8`, is what this station sends for "no tool"). Channel 3 (hot air) has no tool field.

Run state (bytes 3–5): `0` normal, `1` sleep, `2` H-E, `3` S-E (no tool or sensor
failure), `4` not determined. Seen on the station:
- `1` when channel 1 went to sleep on its sleep timer;
- `4` right after power-on on a channel with no tool, then `3` (S-E);
- `0` on a channel that is off, and on the hot-air channel while it was on and showed
  SLP because the gun was in its stand: that kind of sleep is not reported here.

`2` (H-E, presumably a heater error) was not seen.

Observed behaviour:
- **Units.** With °F selected (bit 0), all temperatures in every reply are in °F
  (320 °C set → 608).
- **Power-on.** For about a second after power-on the station replies with placeholders:
  tool byte `00`, set 50 °C on channels 1 and 2, actual 25 °C on all channels. For a few
  seconds after that the actual temperatures read low (4–11 °C at room temperature).
- **No tool.** A channel with no tool reports set temperature 50 and a meaningless
  actual temperature, and cannot be turned on from the front panel (whether `C2x` is
  refused too is not checked).

The example in the Chinese manual (p. 14) fits this layout: `08 FF 00 00 03 03 19 017C
0032 0032 017C 001F 001F` is shown as °C, beep on; channels 1 and 2 off, unknown tool,
S-E, 31 °C; channel 3 (AP-552B) on, unlocked, 380 °C, air 25, normal; pen off.

The program also parses an older 17-byte `C10` reply (byte 0 flags, three run states,
air, six temperatures, without the tool and pen bytes); this station does not send it.

### `C11`, `C12`, `C13`

```
C11, C12:  byte 0 | byte 1 | actual temperature (BE16)
C13:       byte 0 | byte 1 | air flow | actual temperature (BE16)
```

Bytes 0 and 1 are the same as in `C10`. Checked: `C11` → `00 41 00 16` (22 °C),
`C13` → `00 41 32 00 18` (air 50, 24 °C), matching `C10` read at the same time.

## License

Copyright (c) 2026 nitrotol

The protocol description is distributed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE.md): you may
share and adapt it for any purpose, including commercially, provided you give appropriate
credit, link to the license, and indicate if changes were made.
Summary: https://creativecommons.org/licenses/by/4.0/

"Atten" and "MS-900" are names of the manufacturer's products and are used here only to
identify the hardware this description applies to.
