# Atten MS-900 — PC communication protocol (reverse-engineered, 2026-12-13)

Sources:
- the vendor's program `ms-900-20180523.exe` (MFC, "MS-900 Multifunction maintenance
  system") from the archive linked on the MS-900 page at electrokit.com
  (archive sha256 `582e35a7…b2a5ea`);
- a usbmon capture of that program talking to the station from a Windows VM;
- a check from Linux: the request below gets a valid reply.

## Port

The USB socket on the back panel is an FT232R (`0403:6001`), which shows up in Linux as `/dev/ttyUSB*` (with the udev rule from [atten-ms-900-helper](https://github.com/nitrotol/atten-ms-900-helper) — `/dev/atten`).
115200 baud, 8N1, no flow control. The program raises DTR and RTS, but the station
answers without them as well.

## Request

```
F2 | LEN (2 bytes, big-endian) | AA | ASCII command | CRC16 (2 bytes, little-endian)
```

- `LEN` is the length of `AA` plus the command.
- CRC-16/MODBUS (poly 0xA001 reflected, init 0xFFFF) over the whole frame, starting at `F2`.
- Example: `C10` → `F2 00 04 AA 43 31 30 FC 87`.

Commands follow the "Serial user command" table in the manual: C10…C13 read temperatures,
C2x/C3x turn channels on/off, C5x + 3 digits sets a temperature, C6x is calibration,
C7x sleep, C8x lock. A parameter is appended as digits right after the code (in the
program: `C410/C411` units, `C420/C421` beep, `C810/C811` and so on).
`c?0` (help) is handled by the program itself and never sent to the station.

## Reply

```
06 | F2 | LEN (BE) | AA | 'P' + command code | data | CRC16 (LE)
```

`06` (ACK) comes before the frame. The CRC is computed the same way, from `F2`.

Reply to `C10` (station: all channels off, near room temperature):

```
06 F2 00 17 AA 50 31 30 | 00 41 00 00 00 00 32 | 00DC 0140 0140 0018 001C 0016 | A6 A6
```

Proposed layout of the data (19 bytes), checked against the example in the Chinese manual (p. 14):

| Bytes | Here | Manual example | Probably |
|---|---|---|---|
| 0 | `00` | `08` | bit mask of channels that are on (channel 3 is on there) |
| 1 | `41` | `FF` | flags (units, beep, lock?) |
| 2–5 | `00 00 00 00` | `00 00 03 03` | types of connected tools / state |
| 6 | `32` (50) | `19` (25) | air flow |
| 7–12 | 220, 320, 320 | 380, 50, 50 | set temperatures, order **channel 3, 2, 1** (BE16) |
| 13–18 | 24, 28, 22 | 380, 31, 31 | actual temperatures, channel 3, 2, 1 (BE16) |

Confirmed against the station's display: channel 3 (hot air) = 220, channels 1 and 2 = 320,
so the words go from channel 3 to channel 1. In the manual's example channel 3 (AP-552B)
has set and actual 380, which agrees. The order of actual temperatures was confirmed by a
separate `C11`: the reply `AA 50 31 31 00 41 00 8E` gave 142 °C, the same as the last word
of `C10` (channel 1 cooling down after being turned on by hand). Not yet confirmed: bytes 0–5.

## License

The protocol description is distributed under [CC BY 4.0](LICENSE.md): you may use and adapt it freely, including commercially, with attribution.
