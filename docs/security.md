# Security, unlock, and hosts

Pairing, encryption, unlock codes, the public default unlock key, and what this unit did with a second host. Statuses: [README](../README.md#statuses). Pairing advertisement: [advertising.md](advertising.md). Memory session: [eeprom.md](eeprom.md).

Pairing long-term keys are not in these notes. The public default unlock key is in [Unlock codes](#unlock-codes).

## Security Request

Established: after a subscribe to the first EEPROM notify channel, the cuff sent an SMP Security Request: Bonding, No MITM, Legacy.

A Pairing Failed reply left the link up without encryption. Silence also left the link up. The cuff later dropped the link, about 45 s in those traces. EEPROM notifies did not arrive on that unencrypted path.

## Bond and same-key write

Established: a Just Works pair without writing the current unlock key did not produce unlock prefix `8100`. Unlock after that pair returned `8101`. A later reconnect of that bond failed encryption with `PIN or Key Missing`.

Established in `-P-`: programming opcode `0x02` returned `8200`. Writing the current key returned `8000`. Unlock then returned `8100`. After that write, a BlueZ reconnect used the stored bond and unlock returned `8100`.

Established outside `-P-`: writing the same key returned `8001`. Advertisement was already `01`, not `09`.

A new lab pair later the same day, without `-P-` and without a key write, did not drop the other host's stored bond. That host then connected with the old bond.

## Unlock codes

Unlock is a write to `B305B680-…`: opcode `0x01` and 16 key bytes. The notify reply is 17 bytes. The first two bytes are the code below. The rest of the reply is not published here.

The public default key of [omblepy](https://github.com/userx14/omblepy) is `deadbeaf12341234deadbeaf12341234`. omblepy writes that value on pair (`-p`) and uses the same 16 bytes on a later unlock. That key is public. A cuff paired with omblepy therefore expects it, unless a later client stored a different key.

| Code   | When it appeared on this unit                                                                               |
| ------ | ----------------------------------------------------------------------------------------------------------- |
| `8104` | Unlock without encryption                                                                                   |
| `8101` | Just Works without the same-key write. Fresh stack after a BlueZ bond, stored long-term key not loaded      |
| `8100` | Stored bond and the current key. Stored long-term key loaded, no new pair. Also a wrong key, and a zero key |
| `8200` | Programming opcode `0x02`                                                                                   |
| `8000` | Key write while advertisement byte 1 was `09`                                                               |
| `8001` | Key write while advertisement byte 1 was `01`                                                               |

Established: `8100` is not proof that the key was right. A bitwise invert of the current key returned `8100`. Sixteen zero bytes returned `8100`. After each of those two writes the cuff dropped the link with `0x13` and the screen showed `err`. Start was not sent.

The stable readout path on this unit: stored bond, encryption, current-key unlock `8100`, start kind `8000`, then end kind `8f00`. A fresh stack that did not load the stored long-term key stopped at unlock `8101`. Start was not sent on that path.

## Connection parameters

Established: the cuff sent an L2CAP Connection Parameter Update Request. Default accept kept the link. Reject with result `0x0001` kept the link. Silence of that request kept the link for a 20 s hold. An LL Remote Connection Parameter Request did not appear in the reject and silence traces.

## Two hosts

Established: while the lab host held an encrypted connection, a second adapter scanned, heard no advertisement from this cuff, and could not connect. That matches the advertisement leaving the air during a connection.

Established: a new lab pair without `-P-` left the other host's bond in place. That host connected afterwards with the old bond and encryption, without a new Pairing Request.

Unverified: two hosts connected to this cuff at the same time. The second host did not get that far, because the cuff was not on air.

A foreign central was not observed. These notes have host traces of the lab's own sessions only.
