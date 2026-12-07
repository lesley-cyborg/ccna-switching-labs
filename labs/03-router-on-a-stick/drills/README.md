# Blind Drill: Router-on-a-Stick

Do the guided tickets in [../docs/troubleshooting.md](../docs/troubleshooting.md) first. This drill gives you **no list of faults**, only symptoms.

## Setup

1. Reset both devices. Switch: `erase startup-config`, `delete vlan.dat`, `reload`. Router: `erase startup-config`, `reload`.
2. Cable and address as in the [lab README](../README.md), **including PC default gateways**.
3. Paste `configs/R1.txt` into the router and `configs/SW1.txt` into the switch (these contain the faults).

## Tickets

1. No PC can ping its gateway.
2. Once that is fixed, the VLAN 20 PCs still cannot ping their gateway.
3. PC3 (VLAN 10) cannot ping PC1.
4. From a VLAN 10 PC, SW1 at 192.168.99.2 is unreachable, even though SW1 can ping R1.
5. The console prints CDP native VLAN mismatch messages.

## Goal

Every PC pings its gateway, all four PCs reach each other, SW1 is reachable from every VLAN, and the log is clean.

## Rules

- Predict before you type: write down what `show` should display.
- Fix one fault at a time and re-test, since faults hide each other.
- Work from the bottom up: link, trunk, VLANs, subinterfaces, gateways.
- Stuck? Open [ANSWER-KEY.md](ANSWER-KEY.md) and read only the **Hint** column first.
