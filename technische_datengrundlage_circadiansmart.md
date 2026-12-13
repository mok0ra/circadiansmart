# Technische Datengrundlage: CircadianSmart („Schlaf-System“)

**Projektstand:** Vollständiger Aufbau des NFC-gesteuerten, zirkadianen Schlaf-Wach-Systems in Home Assistant inklusive Fehlerabsicherung (`continue_on_error: true`) und getesteter Abend-Abschaltkette. Der später ergänzte zweite Morgen-Scan (Wake-Up-Check) ist in diesem Stand bewusst **nicht** enthalten. Das dynamische Wachfenster beträgt einheitlich **14 Stunden** (`50.400` Sekunden) mit harter Obergrenze um **23:45 Uhr** (ältere Bezeichnungen mit „T+15h“ sind auf **14 Stunden** vereinheitlicht).

---

## 1. Problemstellung, Architektur & Systemgrenzen

* **Kernidee:** Ein einzelner physischer NFC-Tag steuert kontextabhängig nach Tageszeit den kompletten Schlaf-Wach-Zyklus. Anstatt fester Weck- und Abschaltzeiten berechnet das System beim morgendlichen Aufstehen dynamisch alle abendlichen Warn- und Abschaltzeitpunkte.
* **Eingabepfad (physisch & Ersatzlösung):**
  * **Primär (NFC):** Ein Smartphone scannt einen NFC-Tag, deaktiviert lokal die Schlaf-App und sendet über MacroDroid einen HTTP-Request (`POST` oder `GET`) an den Home-Assistant-Webhook `master_nfc`.
  * **Ersatzlösung ohne Hardware:** Derselbe Webhook kann direkt im Browser aufgerufen werden und durchläuft exakt dieselbe Logik.
* **Angeschlossene Aktoren (reale Entitäten / abstrahierte Rollen):**
  * Deckenlicht (`light.deckenlicht`, Tuya-basiert)
  * Smart-Steckdose für die Espressomaschine (`switch.siebtrager_socket_1`)
  * Sprachassistent / Lautsprecher (`media_player.echo_plus` via Alexa Media Player für Routinen, Spotify-Befehle und TTS/Ansagen)
  * Desktop-PC (Fernsperrung per `shell_command.pc_sperren`)
* **Architekturprinzip:** Eine zentrale Weiche (`00 NFC Master-Weiche`) verteilt eingehende Webhooks zeitabhängig an spezialisierte Teil-Automatisierungen. Alle Automatisierungen laufen im Modus `mode: single`, um Mehrfachausführungen zu verhindern.

---

## 2. Datenmodell (Home-Assistant-Helfer)

| Entität (real) | Alias im Modell | Datentyp | Funktion |
| :--- | :--- | :--- | :--- |
| `input_datetime.aufstehzeit` | `aufstehzeit` | Datum & Uhrzeit | Speichert den Zeitstempel des morgendlichen NFC-Scans. |
| `input_datetime.schlaf_cutoff` | `abschaltzeit` ($T$) | Datum & Uhrzeit | Berechneter Zeitpunkt für den Hard Cut-Off; wird vom Extender verschoben. |
| `input_datetime.schlaf_warnung` | `vorwarnung` ($V$) | Datum & Uhrzeit | Berechneter Zeitpunkt für die Vorwarnung ($T - 30\text{ min}$). |
| `input_boolean.schlaf_override` | `notfall` | Boolesch (`on`/`off`) | Notfall-Bailout: Setzt abendliche Abschaltungen aus und bricht die PC-Sperrschleife sofort ab. Wird beim nächsten Morgen-Scan automatisch auf `off` zurückgesetzt. |

---

## 3. Zeitlogik & Berechnungsformeln

Alle Zeitberechnungen arbeiten mit UNIX-Timestamps in Sekunden:

* **Tageszeit-Routing der Master-Weiche:**
  * **04:00:00 – 12:00:00 Uhr:** Morgen-Routine (`01 Morgen-Scan`)
  * **21:00:00 – 03:00:00 Uhr:** Verlängerung (`Extender`)
  * **12:00:00 – 21:00:00 Uhr & 03:00:00 – 04:00:00 Uhr:** Gesperrt (nur Alexa-Ansage „Master-Scan tagsüber nicht aktiv“, keine Datenänderung)
* **Dynamische Abschaltzeit mit Clamping (14 Stunden / max. 23:45 Uhr):**
  * $t_{\text{auf}} = \text{as\_timestamp}(\text{now}())$
  * $t_{\text{dyn}} = t_{\text{auf}} + 50\,400\,\text{s}$ ($+14\,\text{h}$)
  * $t_{\text{max}} = \text{as\_timestamp}(\text{today\_at}('00{:}00{:}00')) + 85\,500\,\text{s}$ ($23{:}45{:}00\,\text{Uhr}$)
  * $T = \min(t_{\text{dyn}},\; t_{\text{max}})$ — Clamping greift bei jedem Scan nach **09:45 Uhr**.
* **Abgeleitete Zeitpunkte der Abendkette:**
  * **Vorwarnung ($V$):** $T - 1\,800\,\text{s}$ ($T - 30\,\text{min}$)
  * **Letzte Warnung:** $T - 300\,\text{s}$ ($T - 5\,\text{min}$)
  * **Hard Cut-Off:** exakt bei $T$, anschließende Sperrschleife über $30 \times 10\,\text{s} = 300\,\text{s}$ ($T$ bis $T + 5\,\text{min}$)
  * **Lichter aus:** $T + 1\,800\,\text{s}$ ($T + 30\,\text{min}$)
* **Extender-Regel:**
  * Cooldown-Bedingung: `last_triggered` ist `none` oder $(\text{now}() - \text{last\_triggered}) > 1\,200\,\text{s}$ ($20\,\text{min}$).
  * Verschiebung: $T_{\text{neu}} = T_{\text{alt}} + 1\,800\,\text{s}$ ($+30\,\text{min}$) und $V_{\text{neu}} = T_{\text{neu}} - 1\,800\,\text{s}$.

---

## 4. Vollständiger Funktionsablauf & YAML-Code (Stand vor Secondary Scan)

### A. `00 NFC Master-Weiche` (Zentraler Router)

Nimmt den Webhook `master_nfc` entgegen und routet anhand der Uhrzeit. Wichtig ist `skip_condition: false` beim Aufruf des Extenders, damit dessen 20-Minuten-Sperrzeit nicht umgangen wird.

```yaml
alias: "Schlaf-System: 00 NFC Master-Weiche"
description: >-
  Zentrale Weiche: Morgen (04:00-12:00 Uhr), Extender (21:00-03:00 Uhr), Tag
  geblockt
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
              entity_id: automation.schlaf_system_01_morgen_scan
            data:
              skip_condition: true
      - conditions:
          - condition: time
            after: "21:00:00"
            before: "03:00:00"
        sequence:
          - action: automation.trigger
            target:
              entity_id: automation.schlaf_system_extender
            data:
              skip_condition: false
    default:
      - action: media_player.play_media
        target:
          entity_id: media_player.echo_plus
        data:
          media:
            media_content_id: sag Master-Scan tagsüber nicht aktiv
            media_content_type: custom
            metadata: {}
        continue_on_error: true
mode: single
```

### B. `01 Morgen-Scan` (Morgenroutine & Timer-Berechnung, 14 h)

Schaltet Deckenlicht und Siebträger-Steckdose ein, startet die Alexa-Routine „Siebträger vorheizen“, wartet 4 Sekunden, setzt die Lautstärke auf `0.3` (30 %), startet die Spotify-Playlist im Zufallsmodus, setzt den Notfallschalter zurück und berechnet `aufstehzeit`, `schlaf_cutoff` (+14 h / max. 23:45) und `schlaf_warnung` ($T - 30\text{ min}$). Jeder Schritt trägt `continue_on_error: true`, damit ein nicht erreichbares Cloud-Gerät (wie eine Tuya-Lampe mit Fehler `2001`) niemals die Timer-Berechnung oder die restlichen Aktoren blockiert.

```yaml
alias: "Schlaf-System: 01 Morgen-Scan"
description: >-
  Morgen-Routine: Deckenlicht an, Siebträger vorheizen, Lautstärke auf 3,
  Spotify Relaxing Home Mix starten und Timer berechnen (T+14h / max 23:45)
triggers:
  - trigger: webhook
    webhook_id: morgen_scan
    allowed_methods:
      - POST
      - GET
    local_only: false
actions:
  - action: light.turn_on
    target:
      entity_id: light.deckenlicht
    continue_on_error: true
  - action: switch.turn_on
    target:
      entity_id: switch.siebtrager_socket_1
    continue_on_error: true
  - action: media_player.play_media
    target:
      entity_id: media_player.echo_plus
    data:
      media:
        media_content_id: Siebträger vorheizen
        media_content_type: routine
        metadata: {}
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
        media_content_id: spiele Playlist Relaxing Home Mix auf Spotify im Zufallsmodus
        media_content_type: custom
        metadata: {}
    continue_on_error: true
  - action: input_boolean.turn_off
    target:
      entity_id: input_boolean.schlaf_override
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.aufstehzeit
    data:
      timestamp: "{{ as_timestamp(now()) }}"
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.schlaf_cutoff
    data:
      timestamp: >
        {% set dyn_cutoff = as_timestamp(now()) + 50400 %}
        {% set hard_max = as_timestamp(today_at('00:00:00')) + 85500 %}
        {{ [dyn_cutoff, hard_max] | min }}
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.schlaf_warnung
    data:
      timestamp: "{{ states('input_datetime.schlaf_cutoff') | as_timestamp - 1800 }}"
    continue_on_error: true
mode: single
```

### C. `Extender` (+30 Min. Verlängerung mit 20-Minuten-Cooldown)

Prüft über `last_triggered`, ob seit der letzten Verlängerung mehr als `1200` Sekunden vergangen sind, verschiebt `schlaf_cutoff` um `+1800` Sekunden, zieht `schlaf_warnung` auf `T - 1800` Sekunden nach und bestätigt die neue Abschaltzeit per Alexa.

```yaml
alias: "Schlaf-System: Extender"
description: "Verlängert Abschaltzeit um 30 Minuten (max. einmal alle 20 Minuten)"
triggers: []
conditions:
  - condition: template
    value_template: >
      {% set last = state_attr('automation.schlaf_system_extender', 'last_triggered') %}
      {{ last is none or (now() - last).total_seconds() > 1200 }}
actions:
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.schlaf_cutoff
    data:
      timestamp: "{{ as_timestamp(states('input_datetime.schlaf_cutoff')) + 1800 }}"
    continue_on_error: true
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.schlaf_warnung
    data:
      timestamp: "{{ as_timestamp(states('input_datetime.schlaf_cutoff')) - 1800 }}"
    continue_on_error: true
  - action: notify.alexa_media
    data:
      target:
        - media_player.echo_plus
      data:
        type: announce
      message: >
        Verlängert. Neue Abschaltzeit
        {{ states('input_datetime.schlaf_cutoff')[11:16] }} Uhr.
    continue_on_error: true
mode: single
```

### D. `02 Vorwarnung (T-30m)`

Löst exakt zum gespeicherten Zeitpunkt `input_datetime.schlaf_warnung` aus, dimmt das Deckenlicht auf warmes Warnlicht (`2200 K`, `40 %`) und gibt die 30-Minuten-Warnung über Alexa aus.

```yaml
alias: "Schlaf-System: 02 Vorwarnung (T-30m)"
triggers:
  - trigger: time
    at: input_datetime.schlaf_warnung
actions:
  - action: light.turn_on
    target:
      entity_id: light.deckenlicht
    data:
      color_temp_kelvin: 2200
      brightness_pct: 40
    continue_on_error: true
  - action: notify.alexa_media
    data:
      target:
        - media_player.echo_plus
      data:
        type: announce
      message: "In 30 Minuten ist Schluss für heute."
    continue_on_error: true
mode: single
```

### E. `02b Letzte Warnung (T-5m)`

Verwendet einen Template-Trigger (da Home Assistant negative Zeit-Offsets auf `input_datetime` ablehnt) und wird nur ausgeführt, wenn der Notfallschalter aus ist.

```yaml
alias: "Schlaf-System: 02b Letzte Warnung (T-5m)"
triggers:
  - trigger: template
    value_template: >
      {{ now().timestamp() >= as_timestamp(states('input_datetime.schlaf_cutoff')) - 300 }}
conditions:
  - condition: state
    entity_id: input_boolean.schlaf_override
    state: "off"
actions:
  - action: notify.alexa_media
    data:
      target:
        - media_player.echo_plus
      data:
        type: announce
      message: "Noch fünf Minuten bis zur Abschaltung."
    continue_on_error: true
mode: single
```

### F. `03 Hard Cut-Off (T = +14h / max. 23:45)`

Löst bei `input_datetime.schlaf_cutoff` aus (sofern `schlaf_override == off`), führt die Alexa-Routine „Herunterfahren“ aus (Musik aus, Siebträger-Steckdose aus) und startet die `while`-Sperrschleife für den PC (maximal 30 Durchläufe im 10-Sekunden-Takt = 5 Minuten, sofort abbrechbar durch den Notfallschalter).

```yaml
alias: "Schlaf-System: 03 Hard Cut-Off (T+14h)"
triggers:
  - trigger: time
    at: input_datetime.schlaf_cutoff
conditions:
  - condition: state
    entity_id: input_boolean.schlaf_override
    state: "off"
actions:
  - action: media_player.play_media
    target:
      entity_id: media_player.echo_plus
    data:
      media:
        media_content_id: Herunterfahren
        media_content_type: routine
        metadata: {}
    continue_on_error: true
  - repeat:
      while:
        - condition: state
          entity_id: input_boolean.schlaf_override
          state: "off"
        - condition: template
          value_template: "{{ repeat.index <= 30 }}"
      sequence:
        - action: shell_command.pc_sperren
          continue_on_error: true
        - delay: "00:00:10"
mode: single
```

### G. `Lichter aus (T+30m)` & `Notfall-Bailout`

Schaltet 30 Minuten nach `schlaf_cutoff` alle Lichter aus (außer bei aktivem `schlaf_override`). Das Bailout-Skript setzt `input_boolean.schlaf_override` auf `on` und bestätigt per Alexa.

```yaml
# Lichter aus (T+30m)
alias: "Schlaf-System: Lichter aus (T+30m)"
triggers:
  - trigger: template
    value_template: >
      {{ now().timestamp() >= as_timestamp(states('input_datetime.schlaf_cutoff')) + 1800 }}
conditions:
  - condition: state
    entity_id: input_boolean.schlaf_override
    state: "off"
actions:
  - action: light.turn_off
    target:
      entity_id: all
    continue_on_error: true
mode: single
```

```yaml
# Skript: Notfall-Bailout
schlaf_notfall_bailout:
  alias: "Schlaf-System: Notfall-Bailout"
  mode: single
  sequence:
    - action: input_boolean.turn_on
      target:
        entity_id: input_boolean.schlaf_override
    - action: notify.alexa_media
      data:
        target:
          - media_player.echo_plus
        data:
          type: announce
        message: "Notfallmodus aktiv. Die Abschaltung ist bis morgen früh ausgesetzt."
      continue_on_error: true
```

---

## 5. Gefundene Fehler aus Tests & behobene Ursachen

1. **Fehler 1 – Nicht abbrechbare Sperrschleife:** Eine `repeat.count: 30`-Schleife prüfte den Notfallschalter nur vor Beginn der Schleife; ein Bailout während der 5 Minuten stoppte die PC-Sperren nicht. **Lösung:** Umstellung auf `repeat.while` mit Prüfung von `schlaf_override == off` und `repeat.index <= 30` in jeder Iteration.
2. **Fehler 2 – Ungültiger negativer Zeit-Offset:** `trigger: time` mit `at: input_datetime.schlaf_cutoff` und `offset: "-00:05:00"` wird von Home Assistant abgelehnt, sodass `02b Letzte Warnung` komplett entfiel. **Lösung:** Template-Trigger mit Zeitstempel-Differenz (`- 300`).
3. **Fehler 3 – Umgehung des 20-Minuten-Cooldowns:** `automation.trigger` besitzt standardmäßig `skip_condition: true` (zudem führte eine falsche Entity-ID in `state_attr` zu `none`), wodurch der Extender beliebig oft direkt hintereinander ausgelöst werden konnte. **Lösung:** Explizites `skip_condition: false` in `00 NFC Master-Weiche` und exakte Entity-ID im Extender-Template.
4. **Fehler 4 – Totalabbruch bei Cloud-Gerätefehler (`network error:(2001) 2001`):** War das Tuya-Deckenlicht offline, brach `01 Morgen-Scan` bereits nach 0,29 Sekunden beim ersten Schritt ab; Kaffeemaschine, Spotify und Timer wurden nicht ausgeführt. **Lösung:** Durchgehendes `continue_on_error: true` auf allen Aktionen.

---

## 6. Bekannte Systemgrenzen & optionale Ausblick-Funktionen

* **Unbegrenzte Verlängerungen:** Im Basisstand ist nur der Mindestabstand zwischen zwei Extender-Scans (20 min) begrenzt, nicht aber die Gesamtanzahl pro Abend — die Abschaltzeit lässt sich dadurch über 23:45 Uhr hinausschieben. *(Ausblick: zusätzlicher `counter` mit Bedingung `below: 2`.)*
* **Fehlender Morgen-Scan:** Erfolgt zwischen 04:00 und 12:00 Uhr kein Scan, wird für diesen Tag keine neue Abschaltzeit berechnet. *(Ausblick: Fallback-Automatisierung um 12:00 Uhr, die `23:45` als Ersatz-Abschaltzeit setzt, falls `aufstehzeit` nicht von heute stammt.)*
* **Uhr-Sprünge in einer Simulation:** Bei manueller Zeitverstellung über Mitternacht muss der Tageswechsel korrekt fortgeschrieben werden (sonst springt `00:15` fälschlich auf den Beginn desselben Tages zurück und verfälscht Cooldown-Differenzen).

---

## 7. Testmatrix (Basis-Sollverhalten bei 14 Stunden Wachfenster)

| Test | Kategorie | Eingabe / Ausgangslage | Erwartetes Ergebnis |
| :--- | :--- | :--- | :--- |
| **T1** | Normalfall | NFC-Scan um `07:30` | Morgenroutine startet (Licht an, Siebträger an, nach 4 s Spotify 30 %); `T = 21:30`, `V = 21:00`. |
| **T2** | Grenzfall (Clamping) | NFC-Scan um `11:00` | `11:00 + 14 h = 01:00` wird begrenzt auf `T = 23:45`, `V = 23:15`. |
| **T3** | Grenzfall (Tagsperre) | Nach T1 erneuter Scan um `15:00` | Nur Alexa-Ansage „nicht aktiv“; alle gespeicherten Zeitwerte unverändert. |
| **T4** | Normalfall (Extender) | Scan `08:30` (`T = 22:30`), dann Scan um `22:00` | Extender schiebt auf `T = 23:00`, `V = 22:30` + Alexa-Bestätigung. |
| **T5** | Störfall (Cooldown) | Zweiter Extender-Scan 5 min nach T4 (`22:05`) | Abgelehnt wegen `< 20 min` Sperrzeit; `T` bleibt `23:00`. |
| **T6** | Störfall (Bailout) | Notfall-Bailout während laufender Sperrschleife (z. B. `21:30:35` nach T1) | Sperrschleife bricht sofort ab (keine weiteren PC-Sperren), Lichter bleiben um `22:00` an. |
| **T7** | Ersatzlösung | Webhook-Aufruf per Browser (`GET`/`POST`) ohne NFC um `07:30` | Identisches Verhalten wie T1. |
| **T8** | Ablaufkette komplett | Nach T1 (`T = 21:30`) bis `22:01` durchlaufen lassen | Vorwarnung `21:00` (Warmlicht), Letzte Warnung `21:25`, ab `21:30` exakt 30 PC-Sperrbefehle (bis `21:35`), Lichter aus `22:00`. |
| **T9** | Störfall (Gerät offline) | `light.deckenlicht` wirft `network error:(2001) 2001` bei Scan um `07:30` | Routine bricht nicht ab; Steckdose, Spotify und Timer (`T = 21:30`, `V = 21:00`) werden dennoch gesetzt. |
| **A1** | Ausblick 1 | Scan `11:00` (`T = 23:45`), danach 3× Extender im 25-min-Abstand | Ohne Ausblick: 3 Verlängerungen (`T = 01:15`); mit Ausblick: max. 2 (`T = 00:45`). |
| **A2** | Ausblick 2 | Kein Morgen-Scan, Uhr läuft über `12:00` | Ohne Ausblick: keine Abschaltzeit; mit Ausblick: Ersatz-Abschaltzeit `23:45`, Vorwarnung `23:15`. |
