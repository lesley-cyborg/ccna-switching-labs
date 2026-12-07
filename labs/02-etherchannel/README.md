# EtherChannel Lab: LACP, PAgP and Static Bundles

A Cisco Packet Tracer lab that bundles parallel links three different ways (LACP, PAgP and static `on`), confirms spanning tree treats each bundle as one logical link, and practises repairing broken bundles.

## What this lab demonstrates

- The three EtherChannel types and which mode pairs form a bundle
- Configuring bundles on member ports, then trunking on the port-channel interface
- Reading `show etherchannel summary` flags (SU, P, I, s, D)
- Spanning tree treating a bundle as one link with a lower cost than a single member
- Failover: lose a member link and the bundle stays up
- Diagnosing mode, protocol and member-consistency faults

## Topology

```mermaid
graph TD
    SW1["SW1 - Root<br/>Mgmt 192.168.99.1"]
    SW2["SW2<br/>Mgmt 192.168.99.2"]
    SW3["SW3<br/>Mgmt 192.168.99.3"]
    SW1 ===|"Po1 LACP - Fa0/23-24"| SW2
    SW1 ===|"Po2 PAgP - Fa0/21-22"| SW3
    SW2 ===|"Po3 static - Fa0/19-20"| SW3
    PC1["PC1"] --- SW2
    PC2["PC2"] --- SW3
```

Three 2960 switches in a triangle, each side being a two-cable bundle. Use copper cross-over cables between switches (the dashed ones in Packet Tracer), and keep the member port numbers identical at both ends.

| Link | Cables | Protocol | SW-end modes |
|------|--------|----------|--------------|
| Po1 SW1-SW2 | Fa0/23-24 to Fa0/23-24 | LACP | SW1 active, SW2 passive |
| Po2 SW1-SW3 | Fa0/21-22 to Fa0/21-22 | PAgP | SW1 desirable, SW3 auto |
| Po3 SW2-SW3 | Fa0/19-20 to Fa0/19-20 | Static | both `on` |

## Addressing

| Device | Connected to | VLAN | IP address |
|--------|--------------|------|------------|
| PC1 | SW2 Fa0/1 | 10 | 192.168.10.11/24 |
| PC2 | SW3 Fa0/1 | 10 | 192.168.10.12/24 |
| SW1 / SW2 / SW3 | VLAN 99 SVI | 99 | 192.168.99.1 / .2 / .3 (/24) |

## How to run it

1. Place three 2960 switches and two PCs, then cable as in the table. If a switch was used in an earlier lab, reset it first (`erase startup-config`, `delete vlan.dat`, `reload`) so old shutdown ports do not carry over.
2. Paste `configs/SW1.txt`, `SW2.txt`, `SW3.txt`.
3. Set the PC addresses (mask 255.255.255.0, no gateway needed).
4. Give the bundles about 30 seconds to negotiate, then verify.

## Verification

| Check | Command | Expected |
|-------|---------|----------|
| Bundles up | `show etherchannel summary` | Po1(SU), Po2(SU), Po3(SU); members flagged (P) |
| Protocols | same output | Po1 = LACP, Po2 = PAgP, Po3 = `-` (static) |
| Trunk | `show interfaces trunk` | Port-channels trunking, native 999 |
| Spanning tree | `show spanning-tree vlan 10` | Port-channels listed as single interfaces; one of them blocking on SW3 |
| Connectivity | PC1 to PC2 | Success |
| Failover | `shutdown` one member (e.g. SW1 fa0/23), keep pinging | Pings continue; Po1 stays up with one member |

After the failover test, `no shutdown` the member and watch it rejoin.

## Troubleshooting drill

See [docs/troubleshooting.md](docs/troubleshooting.md): five faults (passive/passive, LACP vs PAgP, static vs dynamic, inconsistent member, speed mismatch) with diagnosis and fixes.

## Blind drill

Once the guided tickets are done, try the [blind drill](drills/README.md): pre-broken configs and symptoms only. The answers live in a separate [answer key](drills/ANSWER-KEY.md), so no peeking.

## Key takeaways

- Configure the bundle on the members; configure trunking on the port-channel interface so every member inherits it.
- Both ends must agree on protocol and compatible modes.
- Spanning tree sees one logical link, which is why a bundle gives bandwidth and redundancy without STP blocking members.
- Every member must match in speed, duplex and switchport settings.

## Tools

- Cisco Packet Tracer 7.x or 8.x, Catalyst 2960 switches
