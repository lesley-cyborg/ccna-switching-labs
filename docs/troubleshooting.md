# Troubleshooting Drill

Five faults, applied one at a time to the working network. For each: predict, apply, observe, diagnose with `show` commands, fix, verify. Undo each fault before starting the next.

| # | Fault | Where | Symptom | Diagnose with | Fix |
|---|-------|-------|---------|---------------|-----|
| 1 | Native VLAN mismatch | SW3 g0/1: `switchport trunk native vlan 1` | CDP native VLAN mismatch log messages | `show interfaces trunk` on both ends | `switchport trunk native vlan 999` |
| 2 | VLAN pruned from trunk | SW2 g0/1: `switchport trunk allowed vlan remove 20` | PC2 cannot reach PC4; VLAN 10 still works | `show interfaces trunk` (allowed vs forwarding lists) | `switchport trunk allowed vlan add 20` |
| 3 | Wrong access VLAN | SW3 fa0/1: `switchport access vlan 20` | PC3 cannot reach PC1 | `show vlan brief`, `show interfaces fa0/1 switchport` | `switchport access vlan 10` |
| 4 | VLAN deleted | SW3: `no vlan 20` | PC4 loses connectivity; ports show inactive | `show vlan brief`, `show interfaces fa0/11 switchport` | `vlan 20` / `name Staff` |
| 5 | Rogue root bridge | SW3: `spanning-tree vlan 10,20 priority 0` | Pings still work; root and port roles change | `show spanning-tree vlan 10` on SW1 and SW3 | `no spanning-tree vlan 10,20 priority` |

## Notes

- **Ticket 2:** `allowed vlan remove` is surgical. Without `add` or `remove`, the command overwrites the entire allowed list.
- **Ticket 4:** access ports keep their VLAN assignment when the VLAN is deleted. They go inactive until the VLAN is recreated, and then rejoin automatically.
- **Ticket 5:** the dangerous faults are the silent ones. Prevent it with `spanning-tree guard root` on ports facing access switches.

## A real fault found while building

While building the lab, Fa0/11-20 on one switch were accidentally left in VLAN 99 instead of VLAN 20. Symptom: PC2 could not ping PC4. Found by checking `show vlan brief` on each switch in turn. Lesson: when a ping fails across several switches, verify VLAN membership on **every** switch, not just the one you changed last.
