# Errors and silent paths

What failed, what stayed silent, and what a success code does not prove. Statuses: [README](../README.md#statuses).

## Unlock prefix `8100`

Established: a current-key unlock on a stored bond returned `8100`, and start then returned kind `8000`.

Established: a wrong key and a zero key also returned `8100`. The cuff then dropped the link with `0x13`. The screen showed `err`. Start was not sent.

`8100` without start, and without a later screen check when a write is involved, is not a successful session.

## Screen `err`

Established on this unit:

| Action                    | Reply         | Link             | Screen |
| ------------------------- | ------------- | ---------------- | ------ |
| End with a non-zero code  | kind `8f0f`   | cuff drop `0x13` | `err`  |
| Unlock with a wrong key   | prefix `8100` | cuff drop `0x13` | `err`  |
| Unlock with 16 zero bytes | prefix `8100` | cuff drop `0x13` | `err`  |

The screen stayed on `err` across those three steps until later work.

## Clock lag

Established: write kind `81c0` and an echo of the target clock do not mean that a same-session read of `0x003C` has moved. The screen after power cycle, and a later read-only session, are the checks that closed the write.

## Empty memory and a dropped session

Established: an empty cell is 16 bytes of `0xFF`.

Established: if the host sends start and then disconnects without end, the cuff can stay off the air. A short Bluetooth press brought advertising back.

## Blood Pressure and Current Time

Established: `2A35` indicate produced no frames for 300 s after a confirmed reading.

Established: Current Time `2A2B` read as zeros and produced no notifications. It is not the clock that the screen uses.

## STP frames

Established: writes `70 01`, `70 05`, and `70 06` on the unlock characteristic were rejected with ATT error `Invalid Attribute Value Length` (`0x0d`). No notification arrived. The memory path on this unit is the open WLP session in [eeprom.md](eeprom.md).

## Characteristics that stayed quiet

Established, subscribe without a write:

| Characteristic      | Hold | Frames from the cuff |
| ------------------- | ---- | -------------------- |
| `2A2B` notify       | 20 s | 0                    |
| `2A52` indicate     | 20 s | 0                    |
| `8858EB40-…` notify | 20 s | 0                    |
| `2A19` notify       | 20 s | 0                    |
| `2A99` notify       | 20 s | 0                    |
| `2A9F` indicate     | 20 s | 0                    |

`c195da8a-…` is the exception: the first subscribe produced two frames and a drop. See [gatt.md](gatt.md#other-vendor-characteristics).

## User Data

Established: Date of Birth `2A85` returned application error `0x80` on the lab bond. User Index `2A9A` read `ff`.
