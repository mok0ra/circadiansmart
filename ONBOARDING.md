# CircadianSmart – Onboarding & AI Agent Setup Guide

> **Tip – Set this up with an AI assistant:** You can **copy and paste this entire file 1:1 into any AI assistant or AI agent** (e.g., ChatGPT, Claude, Gemini). The AI will walk you step by step through the setup, ask about your personal wake-up time, hard cut-off time, and smart-home devices, and generate your ready-to-use configuration automatically.

---

## 1. What You Need (Prerequisites & App Capabilities)

### Hardware
- **1× NFC Tag** (e.g., NTAG215 sticker, < \$1) – placed somewhere that forces you to physically get out of bed (e.g., next to your coffee machine, in the bathroom, or at your desk).
- **Smartphone with NFC** (Android or iOS).
- **Smart-Home Hub / Server to control your devices:**
  - **Recommended:** **Home Assistant** — running as a **Docker container**, on a **Raspberry Pi**, mini-PC, or **home server** (Proxmox, Unraid, NAS). This gives you full local control over webhooks, helper variables, dynamic clamping math, 20-minute cooldowns, emergency bailout, and the state-based 30-second PC lock.
  - **Alternative (Light Version):** Direct control via **Alexa Routines** (or Google Home) without a home server — quicker to start, but without dynamic cut-off calculations or recurring PC locking.
- **Devices / Actuators (optional, pick what you have):**
  - Smart ceiling light (e.g., Tuya, Zigbee, Philips Hue)
  - Smart plug (e.g., for an espresso machine / coffee maker)
  - Voice assistant / smart speaker (e.g., Amazon Echo / Alexa for routines, TTS, and Spotify)
  - Desktop PC (optional, lockable via SSH/HTTP `shell_command`)

### Required Smartphone App Capabilities
1. **Alarm App with NFC Dismissal:** An alarm clock app that can only be turned off by physically scanning your NFC tag (e.g., *Sleep as Android* or *Alarmy* on Android, or *Apple Shortcuts + Clock* on iOS).
2. **Automation App with NFC & Webhook Support:** An app that triggers an HTTP webhook request (`POST` or `GET`) whenever you scan that same NFC tag (e.g., *MacroDroid* or *Tasker* on Android, *Apple Shortcuts* on iOS).

---

## 2. Quick 4-Step Setup Overview

1. **Start Home Assistant** (recommended via Docker / home server / Raspberry Pi) and connect your smart-home devices (light, smart plug, Alexa/Echo, optional PC lock command).
2. **Create Helpers & Automations:** Add the 5 helpers (`wake_time`, `sleep_cutoff`, `sleep_warning`, `sleep_override`, `pc_lock_active`), the Emergency Bailout script, and the automations (`00 NFC Master Router` through `04 PC Lock /30s`) with `continue_on_error: true` (reference: [`technical_specification.md`](./technical_specification.md)).
3. **Set Up the Webhook:** Configure a random, private `webhook_id` in `00 NFC Master Router` (URL format: `http://<HOME-ASSISTANT-IP>:8123/api/webhook/<YOUR_WEBHOOK_ID>`).
4. **Link NFC Tag & Test:** Bind both the alarm app and webhook app to the same NFC tag, then verify Morning Scan, Clamping, Extender Cooldown, and Emergency Bailout.

---

## 3. Ready-to-Use AI Agent Instructions (Paste 1:1)

```text
SYSTEM INSTRUCTIONS FOR THE AI ASSISTANT:
The user wants to build their own personalized "CircadianSmart" system (an NFC-driven circadian sleep-wake automation system).
Guide the user step by step in a friendly, clear, and practical manner.

PHASE 1 – SHORT ONBOARDING INTERVIEW (ask these questions concisely before generating any code):
1. Personal Schedule & Timing:
   - When do you normally wake up (weekdays / weekends)?
   - How long should your dynamic wake window be? (Default: 14 hours = 50,400 s)
   - What should your maximum Hard Cut-Off time (latest possible bedtime cap / clamping ceiling) be? (Default: 23:45)
   - Which time window should allow the Morning Scan (Default: 04:00–12:00) and which should trigger the +30 min Extender (Default: 21:00–03:00)?
   - How far ahead should Pre-Warning (Default: T − 30 min, 3× brief warm light blinks) and Final Warning (Default: T − 5 min) fire?
2. Infrastructure & Devices:
   - Do you already run Home Assistant (Docker, Raspberry Pi, home server), or are you starting from scratch / using Alexa Routines only?
   - Which devices do you want to automate (light, coffee machine smart plug, music/Alexa, desktop PC lock)? Should devices like coffee or Spotify auto-turn-off after 1 hour?
3. Smartphone & Apps:
   - Are you on Android (recommended: Sleep as Android + MacroDroid) or iOS (Apple Shortcuts)?

PHASE 2 – INFRASTRUCTURE & WEBHOOK SETUP:
- If Home Assistant is not yet installed, provide a clean Docker Compose setup (or an Alexa-Routines-only alternative if no server is available).
- Generate a random, secure webhook_id and provide step-by-step instructions to configure the NFC trigger + HTTP POST webhook in the user's smartphone app.

PHASE 3 – GENERATE PERSONALIZED CONFIGURATION:
- Based on the user's answers, generate copy-paste-ready Home Assistant YAML:
  1. Helpers (wake_time, sleep_cutoff, sleep_warning, sleep_override, pc_lock_active)
  2. 00 NFC Master Router (time-based choose routing, skip_condition: false when calling Extender)
  3. 01 Morning Scan (custom wake window, clamping formula, 1 h auto-off timers, reset of pc_lock_active & sleep_override)
  4. Extender (+30 min with 20-minute cooldown)
  5. 02 Pre-Warning & 02b Final Warning (template trigger instead of negative time offset)
  6. 03 Hard Cut-Off & 04 PC Lock (state-based via time_pattern every 30 s until next Morning Scan)
  7. Script: Emergency Bailout (sets sleep_override = on and pc_lock_active = off)
- IMPORTANT: Include `continue_on_error: true` on all actions so an unreachable cloud device (e.g., offline smart bulb) never aborts the timer calculation.

PHASE 4 – VERIFICATION CHECKLIST:
- Walk the user through 4 quick live tests (Morning Scan, Hard Cut-Off Clamping, Extender 20-minute Cooldown, and Emergency Bailout) and help troubleshoot any issues.
```
