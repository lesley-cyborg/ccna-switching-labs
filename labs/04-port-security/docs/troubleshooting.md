# Troubleshooting Drill: Port Security

Apply one fault at a time, diagnose, fix, verify.

Useful commands: `show port-security`, `show port-security interface fa0/1`, `show port-security address`, `show interfaces status err-disabled`, `show run interface fa0/1`.

| # | Scenario | Apply | Symptom | Fix |
|---|----------|-------|---------|-----|
| 1 | Unknown device plugged in | Remove PC1's cable, connect Rogue-PC to fa0/1, ping PC2 | fa0/1 goes err-disabled, link light red | Remove Rogue-PC, reconnect PC1, then `shutdown` and `no shutdown` on fa0/1 |
| 2 | Port security on a dynamic port | `interface fa0/10`, `switchport mode dynamic auto`, then `switchport port-security` | Command rejected: port is a dynamic port | `switchport mode access` first, then enable port security |
| 3 | Legitimate PC replaced | Swap PC1 for a different PC (new MAC) on fa0/1 | Violation even though the user is authorised | `clear port-security sticky interface fa0/1`, then `shutdown` and `no shutdown` |
| 4 | Maximum too low for the port | Put a hub with two PCs on fa0/2 (restrict, maximum 1) | One PC works, the other's traffic is dropped; violation counter rises | `switchport port-security maximum 2` (clear old sticky entries if needed) |
| 5 | Sticky addresses not saved | Reload SW1 without `copy running-config startup-config` after learning | After reboot, the first device to speak on each port is learned instead of the original | Learn the right device, then save the configuration |

## What each violation mode does

| Mode | Drops offending frames | Syslog message | Violation counter | Port err-disabled |
|------|------------------------|----------------|-------------------|-------------------|
| shutdown (default) | Yes | Yes | Yes | **Yes** |
| restrict | Yes | Yes | Yes | No |
| protect | Yes | No | No | No |

## Notes

- Fixing the port without removing the cause means it will go err-disabled again.
- `errdisable recovery cause psecure-violation` brings ports back automatically after the recovery interval, but it can hide a recurring problem. Pair it with log monitoring.
- Port security needs a static access or trunk port, never `dynamic`.
- Packet Tracer's counters and log messages can differ slightly from real IOS. The err-disabled behaviour is reliable.
