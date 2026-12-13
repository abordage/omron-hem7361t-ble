# 16-byte record

Each memory cell is 16 bytes. Bit indexes below follow the public parser used by clients of this model: bit 0 is the most significant bit of the 128-bit little-endian value. Statuses: [README](../README.md#statuses).

Empty cell: 16 bytes of `0xFF`.

Live systolic, diastolic, pulse, and record hex are not published here.

## Established

| Field               | Location                       | Evidence on this unit                                                               |
| ------------------- | ------------------------------ | ----------------------------------------------------------------------------------- |
| Systolic            | byte 0, plus 25                | Screen systolic matched the newest slot-1 record                                    |
| Diastolic           | byte 1                         | Same screen match                                                                   |
| Pulse               | byte 2                         | Same screen match                                                                   |
| Year from 2000      | bits 98–103                    | Screen date matched dump timestamps                                                 |
| Month               | bits 82–85                     | Same                                                                                |
| Day                 | bits 86–90                     | Same                                                                                |
| Hour                | bits 91–95                     | Same, including several readings the same day                                       |
| Minute              | bits 68–73                     | Same                                                                                |
| Irregular heartbeat | bit 6 of byte 5, parser bit 81 | Two-heart icon on one slot-1 reading; absent on the neighbouring readings that day  |
| Triple-measure mode | byte 12 equals `0x02`          | Screen triangle on that record. Not a proven atrial-fibrillation indicator          |
| Checksum            | byte 14                        | On every live record in the dumps, byte 14 equals the sum of bytes 0–13, modulo 256 |
| Trailing byte       | byte 15                        | `0x00` on those live records                                                        |

Seconds occupy bits 74–79 and were present in the dumps. The screen does not show seconds. Values 60–63 were not observed. The second field itself is Established as present; the unused high values stay Unverified.

## Unverified

Leave these unnamed until a later screen contrast names them.

| Location                | What this unit showed                                             | Why unnamed                                              |
| ----------------------- | ----------------------------------------------------------------- | -------------------------------------------------------- |
| Bits 96–97              | Always 0                                                          | No screen contrast                                       |
| High nibble of byte 7   | Always 1                                                          | No screen contrast                                       |
| Byte 8                  | Always 0                                                          | No screen contrast                                       |
| Byte 9                  | `1` only on the one record whose irregular-heartbeat bit was true | The two-heart icon is closed on bit 81, not on byte 9    |
| Byte 10                 | Slot 1 ran with the ring and the time. Slot 2 values were small   | Screen did not show the cell number of the newest record |
| Byte 11                 | Always 0                                                          | No screen contrast                                       |
| Byte 12, values 0 and 1 | Both occurred without the triple-measure triangle                 | Difference unnamed                                       |
| Byte 13                 | Always 0                                                          | No screen contrast                                       |
| Cuff fit                | Screen showed only OK                                             | No negative example                                      |
| Position                | Icon not named on the screen                                      | No test                                                  |
| Movement                | Parser bit was false in the dumps                                 | Screen never showed a movement icon                      |
| Seconds 60–63           | Absent from the dumps                                             | No value to interpret                                    |

Do not import cuff-fit, position, or sequence names from other clients until this cuff shows the contrast.

## Start reply

The start reply is a memory-session frame, not a 16-byte record. Length 24 and kind `8000` are Established. Payload bytes are not published here. See [eeprom.md](eeprom.md#start).
