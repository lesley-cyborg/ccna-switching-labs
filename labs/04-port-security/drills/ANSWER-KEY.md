# Answer Key: Port Security Drill

> **Spoilers.** Try the drill first. Read the Hint column only until you are unstuck, and open the fixes last.

| # | Hint | Fault | Evidence | Fix |
|---|------|-------|----------|-----|
| 1 | Which port is missing from `show port-security`? | Fa0/1 was never set to `switchport mode access`, so the port-security commands were rejected ("dynamic port") | Fa0/1 absent from `show port-security`; no sticky MAC | `interface fa0/1`, `switchport mode access`, then re-enter the port-security lines |
| 2 | Compare the maximum column with the spec | Fa0/2 has `maximum 3` instead of 1 | `show port-security`: max 3 | `switchport port-security maximum 1` (clear extra sticky entries) |
| 3 | Compare the violation column with the spec | Fa0/3 is `protect` instead of `shutdown` | `show port-security interface fa0/3` | `switchport port-security violation shutdown` |
| 4 | A hub with two devices on a port | Fa0/4 has `maximum 1` instead of 2 | The hub's second device is dropped; the violation counter climbs | `switchport port-security maximum 2` |
| 5 | Look at which cause auto-recovery is enabled for | `errdisable recovery cause bpduguard` is set instead of `psecure-violation` | `show errdisable recovery` | `errdisable recovery cause psecure-violation` (and `errdisable recovery interval 60`) |

## Not faults

- Fa0/4 has no BPDU Guard. The spec does not require it, and it is a hub port, so leave it.

## Packet Tracer note

Counters and log messages can differ slightly from real IOS. The err-disabled behaviour and `show port-security` output are the reliable parts.
