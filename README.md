# Omron HEM-7361T Bluetooth protocol notes

Protocol notes for one Omron HEM-7361T cuff, sold as the M7 Intelli IT. The cuff stores blood-pressure records in EEPROM and exposes that memory over a vendor Bluetooth Low Energy service after a bond and an unlock.

The notes describe one unit. Another cuff of the same model may differ.

Not affiliated with Omron.

## The cuff

| Part    | What it is                                                                                    |
| ------- | --------------------------------------------------------------------------------------------- |
| Device  | Omron HEM-7361T, DIS name `M7 Intelli IT(ALRU)`, firmware `D.00.7FB-12`                       |
| Radio   | Bluetooth Low Energy. Advertises Blood Pressure service `0x1810` and manufacturer `0x020E`    |
| Memory  | two user slots, 100 records of 16 bytes each, plus a settings area for counters and the clock |
| Display | screen cells `1`–`99`. Advertisement byte `n` is not that cell number                         |
| Pairing | `-P-` on the screen. Manufacturer byte 1 is `09` in that mode and `01` otherwise              |

```mermaid
flowchart LR
  host[Host]
  cuff[HEM-7361T]
  host -->|"GATT: BPS, CTS, DIS, vendor EEPROM"| cuff
  cuff -->|"ADV 0x1810 and manufacturer 0x020E"| host
```

## Main results

- A connectable advertisement carries Flags, TX power, UUID `0x1810`, and 8 bytes of manufacturer data under `0x020E`. SCAN_RSP carries only the local name. [advertising.md](docs/advertising.md)
- Memory lives behind vendor service `ECBE3980-…`. A stored bond, encryption, unlock prefix `8100`, start kind `8000`, then end kind `8f00`. [eeprom.md](docs/eeprom.md) [security.md](docs/security.md)
- Unlock prefix `8100` is not proof of the right key. A wrong key and a zero key also returned `8100`, then the screen showed `err`. [security.md](docs/security.md#unlock-codes)
- The public omblepy default unlock key is `deadbeaf12341234deadbeaf12341234`. [security.md](docs/security.md#unlock-codes)
- The start reply is 24 bytes, kind `8000`. These notes keep length and kind only. [eeprom.md](docs/eeprom.md#start)
- A 16-byte record holds systolic, diastolic, pulse, date, time, irregular heartbeat, and a checksum. Several other fields stay Unverified. [record-format.md](docs/record-format.md)
- Blood Pressure Measurement `2A35` stayed silent for 300 s after a measurement. The cuff clock is the EEPROM block at `0x003C`, not Current Time `2A2B`. [gatt.md](docs/gatt.md)
- A clock write to `0x0080` can be accepted while a same-session read of `0x003C` still shows the old time. The live check is the screen after the cuff is switched off and on. [eeprom.md](docs/eeprom.md#clock)
- While one host holds a connection, a second adapter did not hear the cuff. A later lab pair did not drop the other host's bond. Two simultaneous connections were not obtained. [security.md](docs/security.md#two-hosts)

## Using the cuff from an app

- Wake advertising with a short Bluetooth press. The window is short.
- Bond, encrypt, unlock, start, then read. A read without that path does not return the slots.
- Treat `8100` as one step. Confirm with start kind `8000` and, when writing, with the screen.
- After a clock write, ignore a same-session read of `0x003C`. Switch the cuff off and on, or read the clock in a later session.
- Do not expect Blood Pressure Measurement indications after a reading. Records are read from EEPROM.
- Close the session with end kind `8f00` and code `0`. An end with a non-zero code returned kind `8f0f` and the screen showed `err`.

## Statuses

Every statement in the documents carries one of two statuses.

| Status      | Meaning                                                                                                                       |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Established | Observed on this unit. Confirmation is a screen match, a later session, or a second run, not an unlock prefix alone           |
| Unverified  | Named by another client, constant in these dumps, or seen once. The text says what is missing. The name is not used as a fact |

## How the data was obtained

A Linux host connected as a GATT client, one connection at a time, and logged advertisements, reads, writes, notifications, and errors. Screen numbers were read from the cuff and compared with the same dumps. Bonding used BlueZ. Some later connections loaded that stored bond into a second stack. Pairing keys, the device address, the full local name, raw captures, and live measurement numbers are not in these notes. The public omblepy default unlock key is in [security.md](docs/security.md#unlock-codes).

Frames in the documents are hex, as assembled from the 16-byte notify chunks. A start reply is described by length and kind only.

## Do not send

These were never written to this cuff, on purpose.

| What                               | Why                                                                           |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| Current Time `2A2B`                | The clock that the screen uses is the EEPROM block. A CTS write was not tried |
| Record Access Control Point `2A52` | A subscribe without a write produced no indications. A write was not tried    |
| A new unlock key                   | These notes cover the key already stored on the unit                          |
| Firmware or OTA commands           | Firmware update path                                                          |
| Sensor calibration                 | Not part of the memory readout                                                |

## Documents

| File                                           | What is in it                                                                |
| ---------------------------------------------- | ---------------------------------------------------------------------------- |
| [docs/advertising.md](docs/advertising.md)     | Advertisement, SCAN_RSP, manufacturer `0x020E`, pairing mode `-P-`           |
| [docs/gatt.md](docs/gatt.md)                   | Services, DIS, Blood Pressure, Current Time, User Data, RACP, vendor service |
| [docs/security.md](docs/security.md)           | Security Request, bond, default unlock key, unlock codes, two hosts          |
| [docs/eeprom.md](docs/eeprom.md)               | Frame, start, counters, clock, slots, end                                    |
| [docs/record-format.md](docs/record-format.md) | 16-byte record, Established fields, Unverified fields, checksum              |
| [docs/errors.md](docs/errors.md)               | Empty cells, silent characteristics, `err`, rejected STP frames, clock lag   |

## Sources

Blood Pressure: [Blood Pressure Service 1.1.1](https://www.bluetooth.com/specifications/specs/blood-pressure-service-1-1/), Bluetooth SIG.

Current Time: [Current Time Service 1.1](https://www.bluetooth.com/specifications/specs/current-time-service-1-1/), Bluetooth SIG.

Vendor EEPROM framing follows the public Omron WLP layout used by clients such as [omblepy](https://github.com/userx14/omblepy). Field names that this cuff did not confirm stay Unverified.

## License

Copyright (c) 2026 Pavel Bychko.

[CC BY 4.0](LICENSE). Contact: [https://abordage.dev](https://abordage.dev), `box@abordage.dev`.
