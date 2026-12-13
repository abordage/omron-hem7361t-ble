# EEPROM session

Vendor memory path after a stored bond, encryption, and a current-key unlock. Statuses: [README](../README.md#statuses). Unlock codes: [security.md](security.md#unlock-codes). Record bytes: [record-format.md](record-format.md).

## Frame

Established: a request or a reply is one frame, split into 16-byte chunks on the four TX or RX characteristics.

| Offset | Meaning                                                        |
| ------ | -------------------------------------------------------------- |
| 0      | total frame size in bytes                                      |
| 1–2    | kind                                                           |
| 3–4    | EEPROM address, big-endian                                     |
| 5      | number of data bytes                                           |
| 6…     | data                                                           |
| −2     | `0x00`                                                         |
| −1     | XOR of every other byte, so the XOR of the whole frame is zero |

Kinds observed on this unit:

| Kind   | Meaning                             |
| ------ | ----------------------------------- |
| `0100` | read request                        |
| `01c0` | write request                       |
| `8100` | read reply                          |
| `81c0` | write reply                         |
| `0800` | start request                       |
| `8000` | start reply                         |
| `0f00` | end request                         |
| `8f00` | end reply, success                  |
| `8f0f` | end reply after a non-zero end code |

## Start

Established: start request `08 00 00 00 00 10 00 18`. Last byte is the XOR, not an EEPROM length.

The reply on this unit was 24 bytes, kind `8000`, header address `0x0000`, data length 16, XOR 0. Two notify chunks assembled that frame. The same length and kind came back in later sessions the same day.

The 16-byte payload did not match the device address, the local-name suffix, DIS strings, System ID, Reconnection Address, counters, or the clock block. These notes keep length and kind only. The payload is not published here, and it is not treated as an instance identifier.

## Counters

Established: 16 bytes read at `0x0010`. Last written index and unread count sit in that block, two bytes per slot in the public Omron layout. Byte 8 matched advertisement `n` that day.

Unread reset and restore of the saved counters both returned write kind `81c0`. The read after restore matched the saved block. A normal end then returned `8f00`.

## Clock

Established: the clock block is read at `0x003C` and written at `0x0080`. Bytes 8–13 are year from 2000, month, day, hour, minute, second. Byte 14 is the sum of bytes 0–13, modulo 256. Byte 15 is `0x00`. Prefix bytes 0–7 were kept on every write. The meaning of that prefix is Unverified.

A write returned `81c0` and echoed address `0x0080` and the 16 target bytes. A read of `0x003C` in the same session still showed the old clock. End then returned `8f00`. After the cuff was switched off and on, the screen showed the written time. A later session that only read `0x003C` matched that screen.

Success of a clock write is write kind `81c0` and end kind `8f00` with code `0`. A same-session read of `0x003C` is not that proof.

Current Time `2A2B` did not carry this clock. See [gatt.md](gatt.md#current-time).

## Slots

Established: two user slots, 100 records of 16 bytes. Slot 1 starts at `0x0098`. Slot 2 starts at `0x06D8`. An empty cell is 16 bytes of `0xFF`.

On the morning readout, slot 1 held 100 records and slot 2 held 4 records plus 96 empty cells. Screen contrast later used those dumps. Live measurement numbers are not published here.

A read of an empty record can return a short frame. The public clients then treat the cell as 16 bytes of `0xFF`.

## End

Established: end request `08 0f 00 00 00 00 07` returned an 8-byte reply, kind `8f00`, XOR 0.

A non-zero end `08 0f 0f 0f 0f 00 00 08` returned kind `8f0f`. The cuff dropped the link with `0x13`. The screen showed `err`.

If the host disconnects after start and never sends end, the cuff can stay silent on the next scan until a short Bluetooth press.
