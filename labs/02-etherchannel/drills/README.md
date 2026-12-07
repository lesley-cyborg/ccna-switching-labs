# Blind Drill: EtherChannel

Do the guided tickets in [../docs/troubleshooting.md](../docs/troubleshooting.md) first. This drill gives you **no list of faults**, only symptoms.

## Setup

1. Reset all three switches: `erase startup-config`, `delete vlan.dat`, `reload`.
2. Cable and address everything exactly as in the [lab README](../README.md): same ports, same PC addresses.
3. Paste `configs/SW1.txt`, `SW2.txt` and `SW3.txt` (these contain the faults).

## Tickets

1. No bundle is up. PC1 cannot ping PC2, and the switches cannot reach each other's management addresses.
2. After you get the bundles up, the consoles print native VLAN mismatch messages.
3. Audit: the trunk allowed list must be identical on both ends of every link.

## Goal

`show etherchannel summary` shows Po1, Po2 and Po3 as **SU** with members flagged **P**, PC1 pings PC2, there are no mismatch messages, and `show interfaces trunk` agrees on both ends of every link.

## Rules

- Predict before you type: write down what `show` should display.
- Fix one fault at a time and re-check, since faults hide each other.
- Use only `show` commands to diagnose, and compare **both ends** of every link.
- Stuck? Open [ANSWER-KEY.md](ANSWER-KEY.md) and read only the **Hint** column first.
