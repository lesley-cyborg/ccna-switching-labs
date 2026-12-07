# Troubleshooting Drill: EtherChannel

Apply one fault at a time to the working network, diagnose with `show` commands, fix, verify. Start every ticket from a saved, working baseline.

Key command: `show etherchannel summary`. Flags: **SU** = bundle in use (S = layer 2, U = in use), **P** = member bundled, **I** = stand-alone, **s** = suspended, **D** = down.

| # | Fault | Apply | Symptom | Fix |
|---|-------|-------|---------|-----|
| 1 | Passive on both ends | SW1: `interface range fa0/23-24` then `no channel-group 1` and `channel-group 1 mode passive` | Po1 never forms; members show **I** (stand-alone) | Set one end to `active` |
| 2 | Protocol mismatch (LACP vs PAgP) | SW3: `interface range fa0/21-22`, `no channel-group 2`, `channel-group 2 mode active` | Po2 does not bundle; SW1 is PAgP, SW3 is now LACP | Match the protocol: `mode auto` or `desirable` on SW3 |
| 3 | Static vs dynamic | SW2: `interface range fa0/19-20`, `no channel-group 3`, `channel-group 3 mode active` | Static side (`on`) bundles, LACP side does not; unstable link | Both `on`, or both LACP (`active`/`passive`) |
| 4 | Member with different switchport settings | SW2: `interface fa0/24`, `switchport trunk allowed vlan 10` | One member suspended (**s**) on real IOS | Make the member match the port-channel, or set the allowed list on `interface port-channel 1` |
| 5 | Speed mismatch on one member | SW3: `interface fa0/22`, `speed 10` | Member drops out of the bundle | `speed auto` |

## Diagnosing

1. `show etherchannel summary`: which flags, which protocol?
2. `show etherchannel port-channel` and `show etherchannel detail`: why a member was rejected
3. `show interfaces trunk` and `show run interface <member>`: do all members match?
4. Check **both ends**: a bundle is a two-sided agreement.

## Pairing rules (memorise these)

| Side A | Side B | Result |
|--------|--------|--------|
| active | active or passive | LACP bundle |
| passive | passive | No bundle |
| desirable | desirable or auto | PAgP bundle |
| auto | auto | No bundle |
| on | on | Static bundle |
| on | anything else | No bundle |
| LACP | PAgP | Never bundle |

## Packet Tracer note

Packet Tracer is more forgiving than real IOS. Ticket 4 (member suspended on inconsistent settings) may not trigger. Treat it as theory or reproduce it in GNS3 with an IOSvL2 image.
