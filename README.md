# VLAN Segmentation, Hardened Trunks and Spanning Tree: Three-Switch Campus Lab

A Cisco Packet Tracer lab that builds a small three-switch campus network from scratch: VLAN segmentation, hardened 802.1Q trunks, Rapid PVST+ root placement, edge-port protection and a management VLAN, followed by a five-ticket troubleshooting drill.

Built while working through CCNA switching material (VLANs, trunks, spanning tree).

## What this lab demonstrates

- VLAN design and access-port assignment (Students, Staff, Management, Parking)
- Hardened 802.1Q trunks: static mode, DTP disabled (`nonegotiate`), restricted allowed list, non-default native VLAN
- Rapid PVST+ with a deliberately placed primary and secondary root bridge
- Edge protection with PortFast and BPDU Guard on user ports
- Unused ports parked in a dead-end VLAN and shut down
- A management VLAN with SVIs on every switch
- Methodical troubleshooting using only `show` commands

## Topology

```mermaid
graph TD
    SW1["SW1 - Root Bridge<br/>Mgmt 192.168.99.1"]
    SW2["SW2 - Backup Root<br/>Mgmt 192.168.99.2"]
    SW3["SW3 - Access<br/>Mgmt 192.168.99.3"]
    SW1 ---|"g0/1 - g0/1"| SW2
    SW1 ---|"g0/2 - g0/1"| SW3
    SW2 ---|"g0/2 - g0/2 (blocked by STP)"| SW3
    PC1["PC1 VLAN 10"] --- SW2
    PC2["PC2 VLAN 20"] --- SW2
    PC3["PC3 VLAN 10"] --- SW3
    PC4["PC4 VLAN 20"] --- SW3
```

Three Catalyst 2960 switches wired as a triangle. The loop gives spanning tree something to block, which is what makes the lab worth running.

## Addressing plan

| VLAN | Name | Subnet | Purpose |
|------|------|--------|---------|
| 10 | Students | 192.168.10.0/24 | Student desks (Fa0/1-10) |
| 20 | Staff | 192.168.20.0/24 | Staff desks (Fa0/11-20) |
| 99 | Management | 192.168.99.0/24 | Switch SVIs |
| 999 | Parking-Native | none | Native VLAN on trunks and parking for unused ports |

| Device | Port | VLAN | IP address |
|--------|------|------|------------|
| PC1 | SW2 Fa0/1 | 10 | 192.168.10.11/24 |
| PC2 | SW2 Fa0/11 | 20 | 192.168.20.12/24 |
| PC3 | SW3 Fa0/1 | 10 | 192.168.10.13/24 |
| PC4 | SW3 Fa0/11 | 20 | 192.168.20.14/24 |

No default gateway is set on the PCs: there is no router, so VLANs are intentionally isolated from each other.

## Repository layout

```
.
├── README.md
├── LICENSE
├── configs/          # Full running configs: paste into each switch
│   ├── SW1.txt
│   ├── SW2.txt
│   └── SW3.txt
├── docs/
│   └── troubleshooting.md   # Five-ticket drill with answers
└── topology/         # Packet Tracer .pkt file and screenshot
```

## How to run it

1. Open Cisco Packet Tracer and place three 2960 switches and four PCs.
2. Cable the triangle as shown above, plus the four PCs on the ports in the table.
3. Paste `configs/SW1.txt`, `SW2.txt` and `SW3.txt` into the respective switch CLIs. If a paste drops lines, send it in smaller chunks.
4. Set the PC IP addresses with the mask 255.255.255.0 and no gateway.
5. Wait about 30 seconds for the links to settle, then run the verification below.

## Verification

| Check | Command | Expected result |
|-------|---------|-----------------|
| Trunks | `show interfaces trunk` | Native VLAN 999, allowed 10,20,99, status trunking |
| VLANs | `show vlan brief` | Access ports in the correct VLAN, nothing left in VLAN 1 |
| Root bridge | `show spanning-tree vlan 10` on SW1 | "This bridge is the root" |
| Blocked link | `show spanning-tree vlan 10` on SW3 | Gi0/1 Root FWD, Gi0/2 Altn BLK |
| Edge ports | `show spanning-tree interface fa0/1 detail` | PortFast and BPDU Guard enabled |
| Same-VLAN reachability | PC1 to PC3, PC2 to PC4 | Success |
| VLAN isolation | PC1 to PC2 | Fails by design |
| Management | `ping 192.168.99.3` from SW1 | Success |

## Troubleshooting drill

See [docs/troubleshooting.md](docs/troubleshooting.md) for five deliberately injected faults (native VLAN mismatch, pruned VLAN, wrong access VLAN, deleted VLAN, rogue root bridge), each with symptom, diagnosis commands and fix.

## Key takeaways

- A trunk can be "up" while STP blocks it: read the "forwarding and not pruned" section of `show interfaces trunk`.
- `switchport trunk allowed vlan` without `add` or `remove` overwrites the whole list.
- Deleting a VLAN does not reassign its ports; they go inactive until it is recreated.
- Silent faults (like a rogue root) are the most dangerous: guard the root with `spanning-tree guard root`.
- When a cross-switch ping fails, verify VLAN membership on every switch.

## Tools

- Cisco Packet Tracer (8.x or 9.x), Catalyst 2960 switches, PC-PT end devices

## License

Released under the [MIT License](LICENSE).
