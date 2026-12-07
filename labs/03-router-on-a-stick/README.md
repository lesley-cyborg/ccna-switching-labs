# Inter-VLAN Routing Lab: Router-on-a-Stick

A Cisco Packet Tracer lab where one physical router link carries several VLANs and routes between them using 802.1Q subinterfaces. Builds on the VLAN and trunk basics from lab 01.

## What this lab demonstrates

- Why VLANs need a layer 3 device to talk to each other
- One trunk from switch to router, one subinterface per VLAN
- `encapsulation dot1Q <vlan>` and native VLAN handling on subinterfaces
- Default gateways on PCs, and a default gateway on a layer 2 switch for management
- Following a routed packet with `tracert`
- Troubleshooting a routed-VLAN network layer by layer

## Topology

```mermaid
graph TD
    R1["R1 - Router<br/>g0/0 subinterfaces .10 .20 .99 .999"]
    SW1["SW1 - 2960<br/>Mgmt 192.168.99.2"]
    R1 ===|"802.1Q trunk: R1 g0/0 - SW1 g0/1"| SW1
    PC1["PC1 VLAN 10"] --- SW1
    PC3["PC3 VLAN 10"] --- SW1
    PC2["PC2 VLAN 20"] --- SW1
    PC4["PC4 VLAN 20"] --- SW1
```

Devices: one Cisco 2911 (or 1941) router, one 2960 switch, four PCs. Cable R1 g0/0 to SW1 g0/1 with a straight-through cable.

## Addressing

| VLAN | Name | Subnet | Gateway (R1 subinterface) |
|------|------|--------|---------------------------|
| 10 | Students | 192.168.10.0/24 | 192.168.10.1 (g0/0.10) |
| 20 | Staff | 192.168.20.0/24 | 192.168.20.1 (g0/0.20) |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 (g0/0.99) |
| 999 | Native | none | g0/0.999 (untagged) |

| Device | Port | VLAN | IP | Gateway |
|--------|------|------|----|---------|
| PC1 | SW1 Fa0/1 | 10 | 192.168.10.11/24 | 192.168.10.1 |
| PC3 | SW1 Fa0/2 | 10 | 192.168.10.13/24 | 192.168.10.1 |
| PC2 | SW1 Fa0/11 | 20 | 192.168.20.12/24 | 192.168.20.1 |
| PC4 | SW1 Fa0/12 | 20 | 192.168.20.14/24 | 192.168.20.1 |
| SW1 | VLAN 99 SVI | 99 | 192.168.99.2/24 | 192.168.99.1 |

## How to run it

1. Place R1, SW1 and four PCs; cable as above.
2. Paste `configs/SW1.txt` into the switch and `configs/R1.txt` into the router.
3. Set each PC's IP, mask 255.255.255.0 **and gateway** (this lab needs one).
4. Wait for the router subinterfaces to come up, then verify.

## Verification

| Check | Command or action | Expected |
|-------|-------------------|----------|
| Trunk | `show interfaces trunk` on SW1 | g0/1 trunking, native 999, allowed 10,20,99 |
| Subinterfaces | `show ip interface brief` on R1 | g0/0 and all subinterfaces up/up |
| Routes | `show ip route` on R1 | Connected routes for 192.168.10.0, .20.0 and .99.0 |
| Same VLAN | PC1 to PC3 | Success (switched, never touches the router) |
| Inter-VLAN | PC1 to PC2 | Success (routed); first ping may time out during ARP |
| Path | `tracert 192.168.20.12` from PC1 | First hop 192.168.10.1, then the destination |
| Management | `ping 192.168.99.1` from SW1 | Success |

## Troubleshooting drill

See [docs/troubleshooting.md](docs/troubleshooting.md): five faults (wrong dot1Q ID, interface shut, VLAN pruned from the trunk, wrong PC gateway, trunk set to access) with diagnosis and fixes.

## Blind drill

Once the guided tickets are done, try the [blind drill](drills/README.md): pre-broken configs and symptoms only. The answers live in a separate [answer key](drills/ANSWER-KEY.md), so no peeking.

## Key takeaways

- Inter-VLAN traffic goes up to the router and back down the same cable, which is why it is called "on a stick" and why that link is a bottleneck in bigger networks.
- The physical interface stays IP-less; each subinterface owns one VLAN's gateway address.
- A PC that can reach same-VLAN hosts but not its gateway points to a trunk, VLAN or subinterface fault. A PC that reaches its gateway but not other VLANs points to routing.
- Multilayer switches (SVIs) replace this design in larger networks.

## Tools

- Cisco Packet Tracer 7.x or 8.x, Cisco 2911 or 1941 router, Catalyst 2960 switch
