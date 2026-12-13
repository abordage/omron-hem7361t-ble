# GATT

Services and characteristics on the bonded connection. Statuses: [README](../README.md#statuses). EEPROM session: [eeprom.md](eeprom.md).

ATT MTU on the lab bond was 23. DIS Model Number was cut at that MTU.

## Services

Established:

| UUID                                   | Service               |
| -------------------------------------- | --------------------- |
| `0x1800`                               | Generic Access        |
| `0x1801`                               | Generic Attribute     |
| `0x1805`                               | Current Time          |
| `0x180A`                               | Device Information    |
| `0x180F`                               | Battery               |
| `0x1810`                               | Blood Pressure        |
| `0x181C`                               | User Data             |
| `ecbe3980-c9a2-11e1-b1bd-0002a5d5c51b` | Vendor EEPROM         |
| `5df5e817-a945-4f81-89c0-3d4e9759c07c` | Second vendor service |

## Device Information

Established on this unit:

| Characteristic | Value                        |
| -------------- | ---------------------------- |
| `2A00`         | `M7 Intelli IT(ALRU)`        |
| `2A24`         | `M7 Intelli IT(AL` at MTU 23 |
| `2A26`         | `D.00.7FB-12`                |
| `2A29`         | `OMRONHEALTHCARE`            |
| `2A25`         | empty                        |
| `2A27`/`2A28`  | ASCII `0000000000000100`     |

Hardware and software revision strings are Established as those ASCII bytes. What they mean is Unverified.

System ID and the full local name are instance identifiers. They are not published here.

## Blood Pressure

Established: Feature `2A49` read `0700`. Measurement `2A35` is indicate only. A 300 s hold after a confirmed reading received no indication. Records are read from EEPROM, not from `2A35`.

## Current Time

Established: Current Time `2A2B` has read, write, and notify. The read was 10 zero bytes. A 20 s notify hold produced 0 frames. The screen clock matched the EEPROM block at `0x003C`, not this characteristic. A write to `2A2B` was not tried.

## User Data

Established on the lab bond: User Index `2A9A` read `ff`. Date of Birth `2A85` returned application error `0x80`. Database Change Increment `2A99` notify hold 20 s produced 0 frames from the cuff. User Control Point `2A9F` indicate without a write produced 0 frames.

## Record Access Control Point

Established: `2A52` is write and indicate. A subscribe without a write produced 0 indications in 20 s. A write to `2A52` was not tried.

## Battery

Established: `2A19` is read and notify. A 20 s notify hold produced no notification from the cuff. The numeric level is not published here. It changed between reads on the same day.

## Vendor EEPROM service

Established: service `ECBE3980-C9A2-11E1-B1BD-0002A5D5C51B`.

| Role   | Characteristic                         | Properties    |
| ------ | -------------------------------------- | ------------- |
| Unlock | `b305b680-aee7-11e1-a730-0002a5d5c51b` | write, notify |
| RX 0   | `49123040-aee8-11e1-a74d-0002a5d5c51b` | notify        |
| RX 1   | `4d0bf320-aee8-11e1-a0d9-0002a5d5c51b` | notify        |
| RX 2   | `5128ce60-aee8-11e1-b84b-0002a5d5c51b` | notify        |
| RX 3   | `560f1420-aee8-11e1-8184-0002a5d5c51b` | notify        |
| TX 0   | `db5b55e0-aee7-11e1-965e-0002a5d5c51b` | write         |
| TX 1   | `e0b8a060-aee7-11e1-92f4-0002a5d5c51b` | write         |
| TX 2   | `0ae12b00-aee8-11e1-a192-0002a5d5c51b` | write         |
| TX 3   | `10e1ba60-aee8-11e1-89e5-0002a5d5c51b` | write         |

A frame is split into 16-byte chunks, one chunk per channel. See [eeprom.md](eeprom.md).

## Other vendor characteristics

Established: `8858EB40-…` is present, notify only. A 20 s hold produced 0 frames.

Established for the first subscribe: `c195da8a-…` is indicate only. One subscribe produced two frames, then the cuff dropped the link with HCI reason `0x13`. A later subscribe produced 0 frames and the cuff dropped the link again with `0x13`. Date, time, systolic, diastolic, and pulse of the first frame matched the newest slot-1 record. Systolic in that frame was the screen value, without the `+25` encoding of the EEPROM record. Frame hex and the measurement numbers are not published here.

Unverified: remaining bytes of those two frames, and why the second subscribe stayed silent. The minute and second of the newest record were equal that day, so one byte could not be assigned to either field.
