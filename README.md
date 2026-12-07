# CCNA Switching Labs

A growing collection of hands-on Cisco Packet Tracer labs covering the switching half of the CCNA: VLANs, trunks, spanning tree, EtherChannel, inter-VLAN routing and Layer 2 security. Each lab ships with ready-to-paste device configs, a verification checklist and a troubleshooting drill with answers.

## Labs

| # | Lab | Core skills | Guided tickets | Blind drill |
|---|-----|-------------|----------------|-------------|
| 01 | [VLAN, Trunk and STP Campus](labs/01-vlan-trunk-stp-campus) | VLANs, hardened 802.1Q trunks, Rapid PVST+ root placement, PortFast, BPDU Guard, management VLAN | 5 tickets | coming soon |
| 02 | [EtherChannel](labs/02-etherchannel) | LACP, PAgP and static bundles, port-channel trunks, failover | 5 tickets | [drill](labs/02-etherchannel/drills) |
| 03 | [Router-on-a-Stick](labs/03-router-on-a-stick) | Inter-VLAN routing, 802.1Q subinterfaces, native VLAN, gateways | 5 tickets | [drill](labs/03-router-on-a-stick/drills) |
| 04 | [Port Security](labs/04-port-security) | Sticky MACs, shutdown/restrict/protect, err-disabled recovery | 5 scenarios | [drill](labs/04-port-security/drills) |

Suggested order: 01, then 03 (it reuses the VLAN design), then 02 and 04 in either order.

## Repository layout

```
.
├── README.md
├── LICENSE
└── labs/
    └── <nn-lab-name>/
        ├── README.md             # Topology, addressing, steps, verification
        ├── configs/              # Full device configs to paste
        ├── docs/troubleshooting.md   # Guided tickets with answers
        ├── drills/                   # Blind drill (labs 02-04)
        │   ├── README.md             # Symptoms and rules, no answers
        │   ├── ANSWER-KEY.md         # Hints and fixes, kept separate
        │   └── configs/              # Pre-broken configs
        └── topology/             # Packet Tracer .pkt and screenshots
```

## How to use a lab

1. Open the lab's README and build the topology in Packet Tracer.
2. Paste the configs from `configs/` into each device.
3. Run the verification table and confirm every check passes.
4. Open `docs/troubleshooting.md`, predict the symptoms first, then apply each fault and diagnose with `show` commands.
5. For a blind test, reset the devices, paste the configs from `drills/configs/`, and diagnose from symptoms only. Open `ANSWER-KEY.md` last, and read the Hint column before the fixes.

## Tools

Cisco Packet Tracer 7.x or 8.x. Router-on-a-stick uses a Cisco 2911 or 1941; everything else uses Catalyst 2960 switches and PC-PT end devices.

## License

Released under the [MIT License](LICENSE).
