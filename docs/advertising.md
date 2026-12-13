# Advertising

While the cuff is awake it sends a connectable advertisement and a scan response. Statuses: [README](../README.md#statuses). Connection behaviour: [security.md](security.md).

## Connectable advertisement

Established: Flags, TX power `0`, incomplete 16-bit UUID `0x1810`, manufacturer data under company `0x020E`.

Manufacturer payload on 2026-12-13:

| Mode                   | 8 bytes                   |
| ---------------------- | ------------------------- |
| After a slot-1 reading | `01 01 79 00 64 04 00 04` |
| Earlier the same day   | `01 01 78 00 64 04 00 04` |
| Pairing mode `-P-`     | `01 09 79 00 64 04 00 04` |

Byte index 1 is `01` normally and `09` while the screen shows `-P-`. Byte index 2 tracked a day counter. After a slot-1 reading it rose from `78` to `79`. The value `121` (`0x79`) is not a screen cell: the screen lists cells `1`–`99`. It is also not the 100 records stored in slot 1. Selecting user 2 in history did not change these 8 bytes.

An older form `01 01 <n> 00 <n> 01 00 01` did not appear that day. That form is Unverified on this unit.

Unverified: the meaning of byte `64` and of the tail `04 00 04`.

## Scan response

Established: Complete Local Name only. The name starts with `BLESmart` normally and with `BLEsmart` in `-P-`. The rest of the name is an instance suffix and is not published here.

## Second advertisement

Established: a second, non-connectable advertisement carries manufacturer `0x004C`. The 23-byte body is not published here.

## After connect

Established: while a host holds a connection, the cuff leaves the air. A second adapter did not hear it until that connection ended. See [security.md](security.md#two-hosts).
