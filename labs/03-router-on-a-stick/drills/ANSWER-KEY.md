# Answer Key: Router-on-a-Stick Drill

> **Spoilers.** Try the drill first. Read the Hint column only until you are unstuck, and open the fixes last.

| # | Hint | Fault | Evidence | Fix |
|---|------|-------|----------|-----|
| 1 | Check the state of the physical router interface | R1 g0/0 was never enabled (no `no shutdown`) | `show ip interface brief`: g0/0 and all subinterfaces administratively down | `interface g0/0`, `no shutdown` |
| 2 | Compare each subinterface's VLAN ID with its subnet | g0/0.20 uses `encapsulation dot1Q 200` | `show interfaces g0/0.20`: VLAN ID 200 | `encapsulation dot1Q 20` |
| 3 | A host on the right subnet still cannot talk to a neighbour in the same VLAN | SW1 Fa0/2 (PC3) is in VLAN 20 instead of VLAN 10 | `show vlan brief` | `interface fa0/2`, `switchport access vlan 10` |
| 4 | Think about how a layer 2 switch replies to another subnet | SW1 has no `ip default-gateway` | SW1 pings R1 but replies to other subnets go nowhere | `ip default-gateway 192.168.99.1` |
| 5 | How does the router treat untagged frames? | g0/0.999 is missing the `native` keyword | CDP mismatch: switch 999, router 1 | `interface g0/0.999`, `encapsulation dot1Q 999 native` |

Faults 2 and 3 only show up after fault 1 is fixed.
