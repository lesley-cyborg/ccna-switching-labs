# Answer Key: EtherChannel Drill

> **Spoilers.** Try the drill first. Read the Hint column only until you are unstuck, and open the fixes last.

| # | Hint | Fault | Evidence | Fix |
|---|------|-------|----------|-----|
| 1 | Look at the modes on both ends of Po1 | Po1 is `passive` on both SW1 and SW2 | `show etherchannel summary`: Fa0/23-24 stand-alone (I), no bundle | SW1: `interface range fa0/23-24`, `no channel-group 1`, `channel-group 1 mode active` |
| 2 | Compare the protocol column on SW1 and SW3 | Po2 protocol mismatch: SW1 PAgP (`desirable`), SW3 LACP (`active`) | Po2 not formed | SW3: `interface range fa0/21-22`, `no channel-group 2`, `channel-group 2 mode auto` |
| 3 | Which pairings never form a bundle? | Po3 is static (`on`) on SW2 but `passive` on SW3 | Po3 not formed on SW3 | SW3: `interface range fa0/19-20`, `no channel-group 3`, `channel-group 3 mode on` |
| 4 | Read the native VLAN column on both ends of Po2 | SW3 Po2 has no native VLAN line, so it defaults to 1 against SW1's 999 | Native mismatch messages; `show interfaces trunk` | SW3: `interface port-channel 2`, `switchport trunk native vlan 999` |
| 5 | Compare the allowed list on both ends of Po1 | SW1 Po1 allows only VLAN 10, SW2's end allows 10,99 | `show interfaces trunk`: Po1 forwards 10 only | SW1: `interface port-channel 1`, `switchport trunk allowed vlan 10,99` |

Faults 4 and 5 stay hidden until the bundles form.

## Packet Tracer note

Packet Tracer may handle the LACP-versus-PAgP mismatch (fault 2) differently from real IOS. If Po2 bundles anyway, treat it as theory.
