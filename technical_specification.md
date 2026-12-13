# Technical Specification: CircadianSmart (Sleep-Wake System)

**Project Status:** Complete implementation of the NFC-driven circadian sleep-wake system in Home Assistant, including fault tolerance (`continue_on_error: true`), state-based overnight PC locking, and tested evening shutdown chain. The dynamic wake window is uniformly **14 hours** (`50,400` seconds) with a hard cap at **23:45**.

---

## 1. Concept, Architecture & System Boundaries

* **Core Idea:** A single physical NFC tag contextually controls the full daily sleep-wake cycle based on the time of day. Instead of static wake-up and bedtime schedules, the morning scan dynamically calculates all evening warning and shutdown timestamps.
* **Input Path:**
  * **Primary (NFC):** A smartphone scans the NFC tag, locally dismisses the alarm app, and sends an HTTP request (`POST` or `GET`) via MacroDroid (or Apple Shortcuts) to the Home Assistant webhook `master_nfc`.
  * **Fallback without NFC hardware:** Calling the same webhook URL directly in a browser traverses the exact same routing logic.
* **Connected Actuators (Entities / Roles):**
  * Ceiling light (`light.ceiling_light`, Tuya-based)
  * Smart plug for espresso machine (`switch.espresso_socket_1`)
  * Smart speaker / voice assistant (`media_player.echo_plus` via Alexa Media Player for routines, Spotify playback, and TTS announcements)
  * Desktop PC (remote lock via `shell_command.lock_pc`)
* **Architecture Principle:** A central router (`00 NFC Master Router`) dispatches incoming webhooks by time of day to modular automations. Every automation runs in `mode: single` to prevent concurrent execution / race conditions.

---

## 2. Data Model (Home Assistant Helpers)

| Entity | Role | Data Type | Purpose |
| :--- | :--- | :--- | :--- |
| `input_datetime.wake_time` | Wake Time | Date & Time | Stores the timestamp of the morning NFC scan. |
| `input_datetime.sleep_cutoff` | Cut-Off ($T$) | Date & Time | Calculated Hard Cut-Off timestamp; shifted by the Extender. |
| `input_datetime.sleep_warning` | Pre-Warning ($V$) | Date & Time | Calculated Pre-Warning timestamp ($T - 30\text{ min}$). |
| `input_boolean.sleep_override` | Emergency Bailout | Boolean (`on`/`off`) | Suspends all evening shutdowns and immediately cancels the PC lock. Automatically reset to `off` on the next morning scan. |
| `input_boolean.pc_lock_active` | Overnight PC Lock | Boolean (`on`/`off`) | Activated at Hard Cut-Off ($T$); triggers `shell_command.lock_pc` every 30 seconds until cleared by the next Morning Scan or Emergency Bailout. |

---

## 3. Time Logic & Formulas

All time calculations operate on UNIX timestamps in seconds:

* **Master Router Time Windows:**
  * **04:00:00 – 12:00:00:** Morning Routine (`01 Morning Scan`)
  * **21:00:00 – 03:00:00:** Extension (`Extender`)
  * **12:00:00 – 21:00:00 & 03:00:00 – 04:00:00:** Blocked (voice announcement *"Master scan not active during the day"*, no state changes)
* **Dynamic Cut-Off with Clamping (14 hours / max. 23:45):**
  * $t_{\text{wake}} = \text{as\_timestamp}(\text{now}())$
  * $t_{\text{dyn}} = t_{\text{wake}} + 50\,400\,\text{s}$ ($+14\,\text{h}$)
  * $t_{\text{max}} = \text{as\_timestamp}(\text{today\_at}('00{:}00{:}00')) + 85\,500\,\text{s}$ ($23{:}45{:}00$)
  * $T = \min(t_{\text{dyn}},\; t_{\text{max}})$ — Clamping engages for any morning scan after **09:45**.
* **Derived Evening Events:**
  * **Pre-Warning ($V$):** $T - 1\,800\,\text{s}$ ($T - 30\,\text{min}$) — Alexa announcement + 3× brief warm-light blinks (1 s each), then light off.
  * **Final Warning:** $T - 300\,\text{s}$ ($T - 5\,\text{min}$) — Alexa announcement.
  * **Hard Cut-Off:** exactly at $T$ — turns off light, music, and espresso plug, activates `pc_lock_active`, and locks PC every 30 s until next Morning Scan.
* **Extender Rule:**
  * Cooldown condition: `last_triggered` is `none` or $(\text{now}() - \text{last\_triggered}) > 1\,200\,\text{s}$ ($20\,\text{min}$).
  * Shift: $T_{\text{new}} = T_{\text{old}} + 1\,800\,\text{s}$ ($+30\,\text{min}$) and $V_{\text{new}} = T_{\text{new}} - 1\,800\,\text{s}$.

---

## 4. Home Assistant Automations (YAML Reference)

### A. `00 NFC Master Router`

Receives webhook `master_nfc` and routes by time of day. `skip_condition: false` is explicitly required when calling the Extender so its 20-minute cooldown is never bypassed.

```yaml
alias: "Sleep System: 00 NFC Master Router"
description: "Central router: Morning (04:00-12:00), Extender (21:00-03:00), daytime blocked"
triggers:
  - trigger: webhook
    webhook_id: master_nfc
    allowed_methods:
      - POST
      - GET
    local_only: false
actions:
  - choose:
      - conditions:
          - condition: time
            after: "04:00:00"
            before: "12:00:00"
        sequence:
          - action: automation.trigger
            target:
              entity_id: automation.sleep_system_01_morning_scan
            data:
              skip_condition: true
      - conditions:
          - condition: time
            after: "21:00:00"
            before: "03:00:00"
        sequence:
          - action: automation.trigger
            target:
              entity_id: automation.sleep_system_extender
            data:
              skip_condition: false
    default:
      - action: media_player.play_media
        target:
          entity_id: media_player.echo_plus
        data:
          media:
            media_content_id: say Master scan is not active during the day
            media_content_type: custom
        continue_on_error: true
mode: single
```

### B. `01 Morning Scan` (Morning Routine, 1 h Auto-Off & 14 h Timers)

Clears any overnight PC lock, turns on ceiling light and espresso plug, triggers the Alexa preheat routine, waits 4 seconds, sets volume to `0.3`, starts Spotify shuffle playback, resets `sleep_override`, calculates `wake_time`, `sleep_cutoff`, and `sleep_warning`, and turns espresso plug & Spotify off after 1 hour. Every step includes `continue_on_error: true` so an offline cloud device (`network error: 2001`) never aborts timer calculation.

```yaml
alias: "Sleep System: 01 Morning Scan"
description: "Morning routine, 1 h auto-off, unlock PC, and calculate cut-off (T+14h / max 23:45)"
triggers:
  - trigger: webhook
    webhook_id: morning_scan
    allowed_methods: [POST, GET]
    local_only: false
actions:
  - action: input_boolean.turn_off
    target:
      entity_id: input_boolean.pc_lock_active
    continue_on_error: true
  - action: light.turn_on
    target:
      entity_id: light.ceiling_light
    continue_on_error: true
  - action: switch.turn_on
    target:
      entity_id: switch.espresso_socket_1
    continue_on_error: true
  - action: media_player.play_media
    target:
      entity_id: media_player.echo_plus
    data:
      media:
        media_content_id: Preheat Espresso Machine
        media_content_type: routine
    continue_on_error: true
  - delay: "00:00:04"
  - action: media_player.volume_set
    target:
      entity_id: media_player.echo_plus
    data:
      volume_level: 0.3
    continue_on_error: true
  - action: media_player.play_media
    target:
      entity_id: media_player.echo_plus
    data:
      media:
        media_content_id: play playlist Relaxing Home Mix on Spotify in shuffle mode
        media_content_type: custom
    continue_on_error: true
  - action: input_boolean.turn_off
    target:
      entity_id: input_boolean.sleep_override
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.wake_time
    data:
      timestamp: "{{ as_timestamp(now()) }}"
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.sleep_cutoff
    data:
      timestamp: >
        {% set dyn_cutoff = as_timestamp(now()) + 50400 %}
        {% set hard_max = as_timestamp(today_at('00:00:00')) + 85500 %}
        {{ [dyn_cutoff, hard_max] | min }}
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.sleep_warning
    data:
      timestamp: "{{ states('input_datetime.sleep_cutoff') | as_timestamp - 1800 }}"
    continue_on_error: true
  - delay: "01:00:00"
  - action: switch.turn_off
    target:
      entity_id: switch.espresso_socket_1
    continue_on_error: true
  - action: media_player.media_stop
    target:
      entity_id: media_player.echo_plus
    continue_on_error: true
mode: single
```

### C. `Extender` (+30 min with 20-Minute Cooldown)

```yaml
alias: "Sleep System: Extender"
description: "Extends cut-off by 30 minutes (max once every 20 minutes, 21:00-03:00)"
triggers: []
conditions:
  - condition: time
    after: "21:00:00"
    before: "03:00:00"
  - condition: template
    value_template: >
      {% set last = state_attr('automation.sleep_system_extender', 'last_triggered') %}
      {{ last is none or (now() - last).total_seconds() > 1200 }}
actions:
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.sleep_cutoff
    data:
      timestamp: "{{ as_timestamp(states('input_datetime.sleep_cutoff')) + 1800 }}"
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.sleep_warning
    data:
      timestamp: "{{ as_timestamp(states('input_datetime.sleep_cutoff')) - 1800 }}"
    continue_on_error: true
  - action: notify.alexa_media
    data:
      target:
        - media_player.echo_plus
      data:
        type: announce
      message: >
        Extended. New cut-off time is
        {{ states('input_datetime.sleep_cutoff')[11:16] }}.
    continue_on_error: true
mode: single
```

### D. `02 Pre-Warning (T-30m)` & `02b Final Warning (T-5m)`

```yaml
alias: "Sleep System: 02 Pre-Warning (T-30m)"
triggers:
  - trigger: time
    at: input_datetime.sleep_warning
conditions:
  - condition: state
    entity_id: input_boolean.sleep_override
    state: "off"
actions:
  - action: notify.alexa_media
    data:
      target: [media_player.echo_plus]
      data: { type: announce }
      message: "30 minutes left until shutdown."
    continue_on_error: true
  - repeat:
      count: 3
      sequence:
        - action: light.turn_on
          target:
            entity_id: light.ceiling_light
          data:
            color_temp_kelvin: 2200
            brightness_pct: 40
          continue_on_error: true
        - delay: "00:00:01"
        - action: light.turn_off
          target:
            entity_id: light.ceiling_light
          continue_on_error: true
        - delay: "00:00:01"
mode: single
```

```yaml
alias: "Sleep System: 02b Final Warning (T-5m)"
triggers:
  - trigger: template
    value_template: >
      {{ now().timestamp() >= as_timestamp(states('input_datetime.sleep_cutoff')) - 300 }}
conditions:
  - condition: state
    entity_id: input_boolean.sleep_override
    state: "off"
actions:
  - action: notify.alexa_media
    data:
      target: [media_player.echo_plus]
      data: { type: announce }
      message: "Five minutes left until shutdown."
    continue_on_error: true
mode: single
```

### E. `03 Hard Cut-Off`, `04 PC Lock (every 30 s)` & `Emergency Bailout`

```yaml
alias: "Sleep System: 03 Hard Cut-Off (T+14h)"
triggers:
  - trigger: time
    at: input_datetime.sleep_cutoff
conditions:
  - condition: state
    entity_id: input_boolean.sleep_override
    state: "off"
actions:
  - action: light.turn_off
    target:
      entity_id: light.ceiling_light
    continue_on_error: true
  - action: media_player.play_media
    target:
      entity_id: media_player.echo_plus
    data:
      media:
        media_content_id: Shutdown
        media_content_type: routine
    continue_on_error: true
  - action: input_boolean.turn_on
    target:
      entity_id: input_boolean.pc_lock_active
    continue_on_error: true
  - action: shell_command.lock_pc
    continue_on_error: true
mode: single
```

```yaml
alias: "Sleep System: 04 PC Lock (every 30 s)"
description: "State-based overnight PC lock until next Morning Scan or Emergency Bailout (survives restarts)"
triggers:
  - trigger: time_pattern
    seconds: "/30"
conditions:
  - condition: state
    entity_id: input_boolean.pc_lock_active
    state: "on"
  - condition: state
    entity_id: input_boolean.sleep_override
    state: "off"
actions:
  - action: shell_command.lock_pc
    continue_on_error: true
mode: single
```

```yaml
sleep_emergency_bailout:
  alias: "Sleep System: Emergency Bailout"
  mode: single
  sequence:
    - action: input_boolean.turn_on
      target:
        entity_id: input_boolean.sleep_override
    - action: input_boolean.turn_off
      target:
        entity_id: input_boolean.pc_lock_active
    - action: notify.alexa_media
      data:
        target: [media_player.echo_plus]
        data: { type: announce }
        message: "Emergency mode active. Shutdown is suspended until tomorrow morning."
      continue_on_error: true
```

---

## 5. Key Bugs Found During Testing & Fixes

1. **Uninterruptible Lock Loop:** An initial `repeat.count` loop checked the override flag only before starting; triggering bailout mid-loop failed to stop subsequent lock commands. **Fix:** Replaced with a state-based boolean (`pc_lock_active`) + `time_pattern` (`/30 s`) automation that also survives Home Assistant restarts.
2. **Invalid Negative Time Offset:** Home Assistant rejects negative offsets (`offset: "-00:05:00"`) on `input_datetime` time triggers, causing `02b Final Warning` to fail silently. **Fix:** Switched to a boolean `template` trigger comparing UNIX timestamps (`- 300`).
3. **Bypassed 20-Minute Cooldown:** `automation.trigger` defaults to `skip_condition: true`, allowing back-to-back extensions. **Fix:** Explicitly set `skip_condition: false` in `00 NFC Master Router` and verified exact entity IDs in `state_attr`.
4. **Pipeline Abort on Offline Cloud Device (`network error:(2001) 2001`):** An offline Tuya bulb aborted `01 Morning Scan` at step 1, preventing coffee, Spotify, and timer calculation. **Fix:** Added `continue_on_error: true` to every action.

---

## 6. Test Matrix (14-Hour Wake Window)

| Test | Category | Input / Scenario | Expected Result |
| :--- | :--- | :--- | :--- |
| **T1** | Normal | NFC scan at `07:30` | Morning routine starts (light on, espresso on, Spotify 30% after 4 s; espresso & Spotify auto-off after 1 h); `T = 21:30`, `V = 21:00`. |
| **T2** | Edge (Clamping) | NFC scan at `11:00` | `11:00 + 14 h = 01:00` is clamped to `T = 23:45`, `V = 23:15`. |
| **T3** | Edge (Daytime Block) | Second scan at `15:00` after T1 | Voice announcement only; all stored timestamps remain unchanged. |
| **T4** | Normal (Extender) | Scan `08:30` (`T = 22:30`), then Extender at `22:00` | Extender shifts to `T = 23:00`, `V = 22:30` + Alexa confirmation. |
| **T5** | Fault (Cooldown) | Second Extender scan 5 min after T4 (`22:05`) | Rejected due to `≤ 20 min` cooldown; `T` stays `23:00`. |
| **T6** | Fault (Bailout) | Emergency Bailout triggered at `21:31` after T1 | `pc_lock_active` turns `off`, PC unlocks immediately, timeline clears, no further lock ticks fire. |
| **T7** | Full Evening Chain | After T1 (`T = 21:30`) run overnight until next morning | Pre-Warning at `21:00` (3× 1 s warm blink → off), Final Warning at `21:25`, Hard Cut-Off at `21:30` locks PC every 30 s until next Morning Scan. |
| **T8** | Fault (Device Offline) | `light.ceiling_light` throws `network error:(2001) 2001` | Routine does not abort; smart plug, Spotify, and timers (`T = 21:30`, `V = 21:00`) still execute. |
