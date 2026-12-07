# Blind Drill: Port Security

Do the guided scenarios in [../docs/troubleshooting.md](../docs/troubleshooting.md) first. This drill is a **spec audit**: the config below was supposed to meet the spec, and it does not.

## Setup

1. Reset the switch: `erase startup-config`, `delete vlan.dat`, `reload`.
2. Cable PC1-PC3 to Fa0/1-3 and set the addresses from the [lab README](../README.md). Keep Rogue-PC (192.168.10.66/24) uncabled until you test.
3. Paste `configs/SW1.txt` (contains the faults).

## Spec

| Ports | Role | Required behaviour |
|-------|------|--------------------|
| Fa0/1-3 | Desk PCs (VLAN 10) | 1 MAC, sticky, violation **shutdown** |
| Fa0/4 | Meeting-room hub, up to 2 devices | 2 MACs, sticky, violation **restrict** |
| Fa0/5-24 | Unused | VLAN 999, shut down |
| Global | Recovery | err-disabled ports from port security recover automatically |

## Task

Audit `show port-security`, `show port-security interface <x>`, `show port-security address` and `show run`. List every departure from the spec, fix it, and prove each finding where you can by swapping in Rogue-PC. Ping between the PCs first, since sticky MACs only learn when frames arrive.

## Rules

- Predict before you type: write down what `show` should display.
- Fix one fault at a time and re-verify.
- Do not "fix" things the spec does not ask for.
- Stuck? Open [ANSWER-KEY.md](ANSWER-KEY.md) and read only the **Hint** column first.
