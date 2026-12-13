# CircadianSmart – Onboarding & KI-Assistent-Leitfaden

> **Tipp – Direkt mit einer KI einrichten:** Du kannst diese komplette Datei **1:1 kopieren und in einen KI-Assistenten oder KI-Agenten** (z. B. ChatGPT, Claude, Gemini) einfügen. Der Assistent führt dich anschließend Schritt für Schritt durch die Einrichtung, fragt deine persönlichen Zeiten und Geräte ab und erzeugt deine fertige Konfiguration automatisch.

---

## 1. Was du für den Nachbau brauchst (Voraussetzungen)

### Hardware
- **1× NFC-Tag** (z. B. NTAG215 Sticker, < 1 €) – platziert an einem Ort, für den du morgens wirklich aufstehen musst (z. B. Kaffeemaschine, Bad oder Schreibtisch).
- **Smartphone mit NFC** (Android oder iOS).
- **Zentrale / Server zur Geräte-Steuerung:**
  - **Empfohlen:** **Home Assistant** – z. B. als **Docker-Container**, auf einem **Raspberry Pi**, Mini-PC oder **Heim-Server** (Proxmox, Unraid, NAS). Nur damit laufen dynamische Zeitberechnung, Clamping, 20-Min.-Cooldown, Notfall-Bailout und die zustandsbasierte 30-Sekunden-PC-Sperre vollständig lokal und zuverlässig.
  - **Alternative (Light-Variante):** Direkte Steuerung über **Alexa-Routinen** (oder Google Home) ohne eigenen Server – einfacher einzurichten, aber ohne dynamische Formelberechnung und PC-Sperre.
- **Aktoren (optional / je nach Ausstattung):**
  - Smartes Deckenlicht (z. B. Tuya, Zigbee, Philips Hue)
  - Smarte Steckdose (z. B. für Espressomaschine / Siebträger)
  - Sprachassistent / Lautsprecher (z. B. Amazon Echo / Alexa für Ansagen & Musik)
  - Desktop-PC (optional, per SSH/HTTP-Befehl sperrbar)

### Benötigte App-Fähigkeiten auf dem Smartphone
1. **Wecker-App mit NFC-Funktion:** Ein Wecker, der sich morgens erst durch das Scannen des NFC-Tags ausschalten lässt (z. B. *Sleep as Android*, *Alarmy* auf Android oder *Kurzbefehle + Wecker* auf iOS).
2. **Automatisierungs-App mit NFC- & Webhook-Funktion:** Eine App, die beim Scannen desselben NFC-Tags automatisch einen HTTP-Request (`POST` oder `GET`) an deinen Home-Assistant-Webhook sendet (z. B. *MacroDroid* oder *Tasker* auf Android, *Kurzbefehle / Shortcuts* auf iOS).

---

## 2. Kurzüberblick: Einrichtung in 4 Schritten

1. **Home Assistant starten** (empfohlen via Docker / Heim-Server / Raspberry Pi) und deine Smart-Home-Geräte (Licht, Steckdose, Alexa/Echo, optional PC-Sperrbefehl) verbinden.
2. **Helfer & Automatisierungen anlegen:** Die 5 Helfer (`aufstehzeit`, `schlaf_cutoff`, `schlaf_warnung`, `schlaf_override`, `pc_sperre_aktiv`), das Notfall-Bailout-Skript sowie die Automatisierungen (`00 Master-Weiche` bis `04 PC-Sperre`) mit `continue_on_error: true` einrichten (Referenz siehe [`technische_datengrundlage_circadiansmart.md`](./technische_datengrundlage_circadiansmart.md)).
3. **Webhook aufsetzen:** In der `00 NFC Master-Weiche` eine eigene, zufällige `webhook_id` vergeben (URL: `http://<HOME-ASSISTANT-IP>:8123/api/webhook/<DEINE_WEBHOOK_ID>`).
4. **NFC-Tag verknüpfen & testen:** Smartphone-Wecker-App + Webhook-App auf denselben NFC-Tag legen und einmal Morgen-Scan, Clamping, Extender und Notfall-Bailout durchtesten.

---

## 3. Anweisung für KI-Assistenten / KI-Agenten (1:1 nutzbar)

```text
SYSTEM-AUFTRAG FÜR DEN KI-ASSISTENTEN:
Der Nutzer möchte sein eigenes „CircadianSmart“-System (NFC-gesteuertes, zirkadianes Schlaf-Wach-System) aufbauen.
Führe den Nutzer strukturiert, freundlich und praxisnah Schritt für Schritt durch das komplette Setup.

PHASE 1 – KURZES INTERVIEW (stelle die Fragen kompakt und übersichtlich, bevor du Code generierst):
1. Persönlicher Rhythmus & Zeiten:
   - Wann stehst du normalerweise morgens auf (Werktag / Wochenende)?
   - Wie lang soll dein dynamisches Wachfenster sein? (Standard: 14 Stunden = 50.400 s)
   - Wann soll deine maximale Hard-Cut-Off-Zeit (späteste Abschaltzeit / Clamping-Obergrenze) liegen? (Standard: 23:45 Uhr)
   - In welchem Zeitfenster soll der Morgen-Scan aktiv sein (Standard: 04:00–12:00 Uhr) und wann der +30-Min.-Extender (Standard: 21:00–03:00 Uhr)?
   - Wie lange sollen Vorwarnung (Standard: T − 30 min, 3× kurzes Blinken) und letzte Warnung (Standard: T − 5 min) vorher greifen?
2. Infrastruktur & Geräte:
   - Nutzt du bereits Home Assistant (z. B. Docker, Raspberry Pi, Heim-Server) oder startest du bei Null / mit reinen Alexa-Routinen?
   - Welche Geräte sollen morgens an- und abends abgeschaltet werden (Licht, Kaffeemaschine/Steckdose, Musik/Alexa, Desktop-PC sperren)? Sollen Geräte wie Kaffeemaschine oder Musik nach z. B. 1 Stunde automatisch ausgehen?
3. Smartphone & Apps:
   - Nutzt du Android (Empfehlung: Sleep as Android + MacroDroid) oder iOS (Apple Kurzbefehle)?

PHASE 2 – INFRASTRUKTUR & WEBHOOK:
- Falls Home Assistant noch fehlt: Gib eine fertige Docker-Compose-Anleitung (oder Alternative über Alexa-Routinen, falls kein Server gewünscht ist).
- Erzeuge eine sichere, zufällige webhook_id und erkläre die genaue Einrichtung in der gewählten NFC-/Webhook-App auf dem Smartphone des Nutzers.

PHASE 3 – MASSGESCHNEIDERTE KONFIGURATION:
- Erstelle anhand der Antworten fertigen, kopierbaren Home-Assistant-YAML-Code:
  1. Helfer (aufstehzeit, schlaf_cutoff, schlaf_warnung, schlaf_override, pc_sperre_aktiv)
  2. 00 NFC Master-Weiche (zeitbasiertes choose-Routing, skip_condition: false für Extender)
  3. 01 Morgen-Scan (mit individuellen Zeiten, Clamping-Formel, Auto-Aus-Timer und Reset von pc_sperre_aktiv & schlaf_override)
  4. Extender (+30 min mit 20-Minuten-Cooldown)
  5. 02 Vorwarnung & 02b Letzte Warnung (Template-Trigger statt negativem Offset)
  6. 03 Hard Cut-Off & 04 PC-Sperre (zustandsbasiert per time_pattern alle 30 s bis zum nächsten Morgen-Scan)
  7. Skript Notfall-Bailout (setzt schlaf_override = on und pc_sperre_aktiv = off)
- WICHTIG: Verwende auf allen Aktionen `continue_on_error: true`, damit ein einzelnes Offline-Gerät niemals die Timer-Berechnung abbricht.

PHASE 4 – ABSCHLUSSTEST:
- Führe den Nutzer zum Schluss durch 4 kurze Funktionstests (Morgen-Scan, Clamping, Extender-Cooldown, Notfall-Bailout) und hilf bei eventuellen Fehlermeldungen.
```
