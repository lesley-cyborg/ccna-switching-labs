# Port Security Lab: Sticky MACs and Violation Modes

A Cisco Packet Tracer lab that locks down switch access ports with port security: limiting each port to one learned MAC address and comparing the three violation responses (shutdown, restrict, protect).

## What this lab demonstrates

- Enabling port security on a static access port
- Sticky MAC learning, and why it must be saved to survive a reload
- The three violation modes and what each does to the port, logs and counters
- Detecting an unauthorised device and recovering an err-disabled port
- Typical operational problems: replaced hardware, hubs, unsaved configs

## Topology

```mermaid
graph TD
    SW1["SW1 - 2960<br/>VLAN 10 Users"]
    SW1 ---|"Fa0/1 shutdown"| PC1["PC1"]
    SW1 ---|"Fa0/2 restrict"| PC2["PC2"]
    SW1 ---|"Fa0/3 protect"| PC3["PC3"]
    ROGUE["Rogue-PC - not cabled"] -.-|"swap in for the test"| SW1
```

One switch, three legitimate PCs on three differently configured ports, and a fourth "rogue" PC kept unplugged until you swap it in to trigger violations.

## Addressing

| Device | Port | VLAN | IP | Violation mode |
|--------|------|------|----|----------------|
| PC1 | Fa0/1 | 10 | 192.168.10.11/24 | shutdown |
| PC2 | Fa0/2 | 10 | 192.168.10.12/24 | restrict |
| PC3 | Fa0/3 | 10 | 192.168.10.13/24 | protect |
| Rogue-PC | swapped in | 10 | 192.168.10.66/24 | n/a |

No gateway is needed: everything is in one subnet.

## How to run it

1. Place SW1 and four PCs (leave Rogue-PC uncabled). Cable PC1-3 to Fa0/1-3.
2. Paste `configs/SW1.txt`.
3. Set the PC addresses.
4. **Teach the switch the legitimate MACs:** ping PC1 to PC2 to PC3 so each sends a frame. Sticky learning only happens when traffic arrives.
5. Check what was learned, then save: `copy running-config startup-config`.

## Verification and tests

| Step | Action | Expected |
|------|--------|----------|
| 1 | `show port-security` | fa0/1-3 enabled, maximum 1, violation modes as configured |
| 2 | `show port-security address` | One sticky MAC per port (type SecureSticky) |
| 3 | Pings between PC1-3 | Success |
| 4 | Replace PC1's cable with Rogue-PC on Fa0/1 and ping PC2 | Fa0/1 goes **err-disabled**; `show interfaces status err-disabled` lists it |
| 5 | Same swap on Fa0/2 | Port stays up, rogue frames dropped, violation count rises, log message |
| 6 | Same swap on Fa0/3 | Port stays up, rogue frames dropped silently |
| 7 | Recover fa0/1: reconnect PC1, `shutdown` then `no shutdown` | PC1 works again (its sticky MAC is still stored) |

Run `show port-security interface fa0/1` after each step to see the port status, last source address and violation count.

## Troubleshooting drill

See [docs/troubleshooting.md](docs/troubleshooting.md): five real-world scenarios (rogue device, dynamic port, replaced PC, hub on a restricted port, unsaved sticky MACs) plus a violation-mode comparison.

## Blind drill

Once the guided tickets are done, try the [blind drill](drills/README.md): pre-broken configs and symptoms only. The answers live in a separate [answer key](drills/ANSWER-KEY.md), so no peeking.

## Key takeaways

- Port security works at layer 2 on access ports, keyed on source MAC addresses.
- Sticky turns learned addresses into running-config lines. Save them or lose them.
- `shutdown` is the safest default but causes help-desk calls; `restrict` and `protect` keep the port alive at the cost of visibility.
- It limits casual physical access. It does not stop MAC spoofing, so pair it with 802.1X and DHCP snooping on real networks.

## Tools

- Cisco Packet Tracer 7.x or 8.x, Catalyst 2960 switch
