# CircadianSmart

Interactive simulation mockup and technical documentation for **CircadianSmart** — an NFC-driven circadian sleep-wake automation system built on Home Assistant.

## Live Simulation (GitHub Pages)

**[Open Live Demo in Browser →](https://mok0ra.github.io/circadiansmart/)**

## Overview

A single physical NFC tag contextually controls the entire daily and evening cycle based on the time of day:

- **Morning Scan (`04:00–12:00`):** Turns on the ceiling light, espresso machine smart plug (auto-off after 1 h), and Spotify playlist (after a 4 s delay, auto-off after 1 h), clears the overnight PC lock, and dynamically computes the evening cut-off $T = \min(t_{\text{wake}} + 14\,\text{h},\; 23{:}45)$ and pre-warning $V = T - 30\,\text{min}$.
- **Pre-Warning (`T − 30 min`) & Final Warning (`T − 5 min`):** Voice announcements via Alexa and 3× brief warm-light blinks (1 s each), followed by lights off.
- **Hard Cut-Off (`T`):** Turns off light, music, and espresso plug, activates `input_boolean.pc_lock_active`, and enforces a state-based desktop PC lock every 30 seconds (`time_pattern: /30`) until the next morning NFC scan.
- **Extras (`+ Extras`):**
  - **+30 min Extender (`21:00–03:00`):** Shifts $T$ forward by 30 minutes (with a 20-minute cooldown).
  - **Emergency Bailout:** Sets `input_boolean.sleep_override = on`, immediately disables the PC lock, and suspends all evening cut-offs until the next morning scan.

## Repository Contents

- `index.html` / `circadiansmart_sim.html` – Standalone interactive browser simulation including live Home Assistant YAML code highlighting and event logs
- [`ONBOARDING.md`](./ONBOARDING.md) – Quick setup guide designed to be pasted **1:1 into an AI assistant/agent** for guided setup
- [`technical_specification.md`](./technical_specification.md) – Full system architecture, data model, time formulas, Home Assistant YAML automations, and test matrix
