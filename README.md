# CircadianSmart

Interaktives Simulationsmodell und technische Datengrundlage des NFC-gesteuerten, zirkadianen Schlaf-Wach-Systems in Home Assistant.

## Live-Simulation (GitHub Pages)

**[Live-Demo im Browser öffnen →](https://mok0ra.github.io/circadiansmart/)**

## Überblick

Ein einzelner NFC-Tag steuert zeitabhängig den gesamten Tages- und Abendablauf:

- **Morgen-Scan (`04:00–12:00 Uhr`):** Schaltet Deckenlicht, Siebträger (Auto-Aus nach 1 h) und Spotify (nach 4 s Delay, Auto-Aus nach 1 h) ein, hebt die PC-Sperre auf und berechnet dynamisch die Abschaltzeit $T = \min(t_{\text{auf}} + 14\,\text{h};\; 23{:}45\,\text{Uhr})$ sowie die Vorwarnzeit $V = T - 30\,\text{min}$.
- **Vorwarnung (`T − 30 min`) & Letzte Warnung (`T − 5 min`):** Alexa-Ansagen und 3× kurzes Warmlicht-Blinken (je 1 s).
- **Hard Cut-Off (`T`):** Schaltet Licht, Musik und Siebträger ab, aktiviert `input_boolean.pc_sperre_aktiv` und sperrt den Desktop-PC zustandsbasiert alle 30 Sekunden (`time_pattern: /30`) bis zum nächsten Morgen-Scan.
- **Extras (`+ Extras`):**
  - **+30 Min. Extender (`21:00–03:00 Uhr`):** Verschiebt $T$ um +30 Minuten (mit 20-Minuten-Cooldown).
  - **Notfall-Bailout:** Setzt `input_boolean.schlaf_override = on`, deaktiviert die PC-Sperre sofort und setzt alle Abschaltungen bis zum nächsten Morgen-Scan aus.

## Enthaltene Dateien

- `index.html` / `circadiansmart_sim.html` – Eigenständiges interaktives Browser-Simulationsmodell inkl. Live-YAML-Ansicht & Home-Assistant-Log
- [`ONBOARDING.md`](./ONBOARDING.md) – Kurzes Setup-Onboarding (direkt 1:1 als Prompt für einen KI-Assistenten nutzbar)
- [`technische_datengrundlage_circadiansmart.md`](./technische_datengrundlage_circadiansmart.md) – Technische Dokumentation, Datenmodell, Zeitlogik und Home-Assistant-YAML-Automatisierungen
