# Troubleshooting Drill: Router-on-a-Stick

Apply one fault at a time, diagnose with `show` commands, fix, verify. Undo each fault before the next.

| # | Fault | Apply | Symptom | Diagnose with | Fix |
|---|-------|-------|---------|---------------|-----|
| 1 | Wrong VLAN ID on subinterface | R1: `interface g0/0.20`, `encapsulation dot1Q 200` | VLAN 20 PCs cannot reach their gateway; VLAN 10 fine | `show interfaces g0/0.20` (shows VLAN ID 200) | `encapsulation dot1Q 20` |
| 2 | Physical interface shut | R1: `interface g0/0`, `shutdown` | No inter-VLAN routing at all; all subinterfaces down | `show ip interface brief` (administratively down) | `no shutdown` |
| 3 | VLAN missing from trunk | SW1: `interface g0/1`, `switchport trunk allowed vlan remove 20` | VLAN 20 cannot reach gateway; PC2 to PC4 still works | `show interfaces trunk` on SW1 | `switchport trunk allowed vlan add 20` |
| 4 | Wrong default gateway on a PC | PC2: gateway 192.168.20.254 | PC2 reaches PC4 but nothing outside VLAN 20 | PC IP configuration, `ping 192.168.20.1` | Gateway 192.168.20.1 |
| 5 | Router-facing port in access mode | SW1: `interface g0/1`, `switchport mode access` | No VLAN can reach the router | `show interfaces trunk` (g0/1 missing) | `switchport mode trunk` plus native and allowed list |

## Quick diagnosis checklist

1. Can the PC ping its own gateway? If not, the fault is between the PC and the router: VLAN, trunk, subinterface.
2. Can PCs in the same VLAN ping each other? If yes, the access ports are fine.
3. `show ip interface brief` on R1: are all subinterfaces up/up?
4. `show interfaces trunk` on SW1: right VLANs allowed and forwarding?
5. `show ip route` on R1: connected routes for each VLAN subnet?
6. `tracert` from a PC: where does the path stop?

## Notes

- The subinterface number is only a label; the `encapsulation dot1Q` value is what matters. Matching them (`.20` and VLAN 20) is a convention, not a rule.
- Native VLAN must match on both ends. Here the switch uses 999 and R1 has a `.999` subinterface marked `native`.
