# Atten MS-900 — PC communication protocol (reverse-engineered)

Sources:
- the vendor's program `ms-900-20180523.exe` (MFC, "MS-900 Multifunction maintenance
  system") from the archive linked on the MS-900 page at electrokit.com
  (archive sha256 `582e35a7…b2a5ea`): its reply parser and the commands it builds;
- a usbmon capture of that program talking to the station from a Windows VM;
- the user manuals: English (pp. 7–11: display, panel settings, "Serial user command"
  table) and Chinese (pp. 12–15: the PC program, with a decoded `C10` reply on p. 14);
- checks against one station from Linux, 2026-12-13: every field of the `C10` reply was
  watched while settings were changed from the front panel (only read commands were sent).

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
command strings the program builds. A parameter is appended as digits right after the
code; numeric values are three digits, zero-padded (`C51` + `350` → `C51350`,
sleep 10 min → `C71010`).

| Command | Meaning | Status |
|---|---|---|
| `c?0` | help; handled by the program itself, never sent to the station | — |
| `C00` | restore factory settings | not sent |
| `C10` | read all channels | checked |
| `C11` / `C12` / `C13` | read channel 1 / 2 / 3 | checked |
| `C20` | turn all channels on | not sent |
| `C21` / `C22` / `C23` | turn channel 1 / 2 / 3 on | not sent |
| `C24` | turn the desoldering (vacuum) pen on | not sent |
| `C30` … `C34` | the same, off | not sent |
| `C41` + `0`/`1` | temperature unit: `0` °C, `1` °F | not sent |
| `C42` + `0`/`1` | key beep: `0` on, `1` off | not sent |
| `C51` / `C52` / `C53` + 3 digits | set temperature of channel 1 / 2 / 3 | not sent |
| `C54` + 3 digits | hot-air flow of channel 3 | not sent |
| `C61` / `C62` / `C63` + 3 digits | temperature calibration offset, −50…50 °C / −90…90 °F | not sent |
| `C71` / `C72` / `C73` + 3 digits | sleep timer of channel 1 / 2 / 3, 0–120 min, 0 = never | not sent |
| `C80` + `0`/`1` | unlock / lock the parameters of all channels | not sent |
| `C81` / `C82` / `C83` + `0`/`1` | unlock / lock channel 1 / 2 / 3 | not sent |

Notes:
- The English manual prints `C54` as "Temperature value setting of Channel 3", a copy of
  the `C53` line; the program uses `C54` for the air flow.
- Temperature range: 150–500 °C / 302–932 °F according to the English manual, 150–480 °C
  according to the Chinese one; the program itself accepts 50–500. Air flow: the program
  accepts 25–100.
- The program sends `C5x` and `C54` only when the channel is on and not locked.
- The manual table lists `C71`, `C72` only; the program also has `C73`.
- How a negative calibration offset is encoded is not known yet.
- The program has messages for rejected commands ("command undefinition",
  "command's param error", "command's data length error", "command can't execute",
  "command's data not in range"); what the station sends in those cases is not known yet.

## Reply

```
06 | F2 | LEN (BE) | AA | 'P' + command code | data | CRC16 (LE)
```

`06` (ACK) comes before the frame. The CRC is computed the same way, from `F2`.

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

The protocol description is distributed under [CC BY 4.0](LICENSE.md): you may use and adapt it freely, including commercially, with attribution.
