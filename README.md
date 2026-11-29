# SwitchBot Universal Remote lokal in Home Assistant (ohne Cloud & Hub)

Anleitung zur lokalen Einbindung der **SwitchBot Universal-Fernbedienung** per **Bluetooth Classic (HID)** direkt ueber das interne Bluetooth-Modul eines Raspberry Pi (Home Assistant OS).

## 1. Vorbereitung in der SwitchBot-App
1. SwitchBot-App oeffnen -> Universal Remote -> **Geraete verwalten**.
2. **+ (Geraet hinzufuegen)** -> **Steuerung von Drittanbietern** -> **Bluetooth Classic**.
3. Namen vergeben (z. B. `Home Assistant`), Tasten inkl. A/B/C/D belegen, **Speichern** und **Jetzt koppeln** antippen (SwitchBot_XXXX).

## 2. Kopplung auf dem Raspberry Pi (bluetoothctl)
```bash
bluetoothctl
power on
agent on
default-agent
scan on
# Sobald SwitchBot_XXXX (XX:XX:XX:XX:XX:XX) erscheint:
scan off
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
exit
```

## 3. Linux-Input-Namen pruefen
```bash
cat /proc/bus/input/devices
```
Notiere die Namen `SwitchBot_XXXX Keyboard` und `SwitchBot_XXXX Consumer Control`.

## 4. Home Assistant konfigurieren
1. Richte unter **Einstellungen → Geräte & Dienste → Integration hinzufügen → Keyboard Remote** die Eingänge **Keyboard** und **Consumer Control** ein. Aktiviere für beide den Ereignistyp `key_down`. Auf Versionen mit YAML-Einrichtung verwende die [Beispielkonfiguration](configuration_snippet.yaml) mit deinen Gerätenamen und starte HA neu. [Keyboard Remote](https://www.home-assistant.io/integrations/keyboard_remote/)
2. Öffne **Entwicklerwerkzeuge → Ereignisse** und lausche auf `keyboard_remote_command_received`. Drücke eine Taste. Du brauchst den Wert von `device_name` und kannst die Keycodes mit der Tabelle unten vergleichen.

## 5. Braumeister-Blueprint installieren

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FDanielP-1337%2Fhomeassistant-switchbot-universal-remote-local%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fswitchbot_braumeister.yaml)

1. Lege einen Dropdown-Helfer mit **Fire TV**, **Licht**, **Switch Lock Pro** und **Braumeister** an oder verwende deinen vorhandenen Helfer. Heißt die dritte Option bei dir **Schloss**, trage das im Blueprint bei Taste C ein.
2. Importiere den [Blueprint](blueprints/automation/switchbot_braumeister.yaml) über den Button. Bei einer Neuinstallation wähle **Automation erstellen**, gib den Gerätenamen aus dem Ereignis ein und wähle Modus-Helfer, Schrittsensor mit dem Attribut `display_state_code` und Braumeister-Steckdose aus. Speichere die Automation. Für eine bestehende Braumeister-Automation folge dem Abschnitt zum Umstieg. Updates übernimmst du unter **Einstellungen → Automationen & Szenen → Blueprints → Erneut importieren**.
3. Installiere für die Braumeister-Menütasten den Companion `v0.1.0-beta.25` über HACS. Trage im vorhandenen Abschnitt `braumeister_menu` der `configuration.yaml` die `id` deiner Automation als `switchbot_automation_id` in Anführungszeichen ein. Prüfe die Konfiguration und starte Home Assistant Core neu. Die Bridge benötigt `control_enabled`. Für Fortsetzen und verzögerten Start prüft sie zusätzlich `program_control_enabled` und `allow_remote_heating`. [Companion für HACS](https://github.com/DanielP-1337/braumeister-menu-companion/releases/tag/v0.1.0-beta.25)

**Umstieg von der bisherigen Automation.** Pro Tastendruck sollte genau eine Automation den Braumeister bedienen. Stelle den vorhandenen Eintrag in `automations.yaml` auf `use_blueprint` um und behalte dessen `id` und Alias. So bleibt eine an diese ID gebundene Companion-Freigabe zugeordnet. Wähle die Fernbedienung und den Modus-Helfer, für die deine Freigabe gilt. Befinden sich eigene Aktionen für Fire TV, Licht oder Schloss im selben Eintrag, übernimm sie vor der Umstellung in eine eigene Automation. Das [Multi-Modus-Beispiel](automations/switchbot_remote.yaml) enthält auch eine Lichtaktion.

```yaml
# Im vorhandenen Automationseintrag id und alias beibehalten.
# triggers, conditions, actions und mode durch diesen Block ersetzen.
use_blueprint:
  path: DanielP-1337/switchbot_braumeister.yaml
  input:
    remote_name: SwitchBot_XXXX
    mode_helper: input_select.fernbedienung_modus
    step_sensor: sensor.braumeister_aktueller_schritt
    power_switch: switch.braumeister_steckdose
```

Prüfe nach dem Speichern unter **Entwicklerwerkzeuge → YAML** die Konfiguration und lade **Automationen** neu.

**Test am Gerät.** Starte im Hauptmenü (`101`) bei ausgeschalteter Pumpe und Heizung. Drücke **D** (`139`) und prüfe, dass der Helfer **Braumeister** anzeigt. Drücke einmal **OK** (`353`). Wenn das Gerät und der Schrittsensor die Rezeptauswahl (`2015`) zeigen, drücke **Zurück** (`158`). Das Hauptmenü (`101`) erscheint wieder. Der jeweilige HA-Trace enthält die angeforderte Menüaktion und die Bridge-Antwort in `bm_result.result`. [Menüwechsel der Bridge](https://github.com/omphteliba/ha-speidel-braumeister/pull/20)

### Geführter Brauablauf

Der Blueprint benötigt dafür die Companion-Aktion `braumeister_menu.guided_program_key` und einen Schrittsensor mit `display_state_code` und `display_editor_flags`. Die Companion-Freigabe ist an die konfigurierte Automations-ID, die Fernbedienung `SwitchBot_4960` und den Helfer `input_select.fernbedienung_modus` gebunden.

| Anzeige am Kessel | Taste | Wirkung |
| --- | --- | --- |
| Wasser eingefüllt? | OK | Füllstand bestätigen und Pumpenentlüftung starten |
| Laufende Phase mit Pause-Funktion | Zurück | Pause anfordern und die Pausenanzeige abwarten |
| Pausenanzeige mit Fortsetzen | 2× OK | Brauablauf fortsetzen |
| Pausenanzeige mit Abbruch | 2× Zurück | Brauablauf endgültig abbrechen |
| Hopfenkochen starten? | 2× OK | Kochstart bestätigen |

Für **2×** die Taste zweimal einzeln mit etwa einer Sekunde Abstand drücken. Welche Aktionen verfügbar sind, richtet sich nach der Brauphase und den von der Bridge unterstützten Übergängen.

### Tastenbelegung im Braumeister-Profil

![SwitchBot Universal Remote mit Braumeister-Beispielanzeige, vier Modustasten, getrennten Ein- und Ausschalttasten und den vier Tasten zur Menünavigation](docs/images/braumeister-tastenbelegung.png)

Die Grafik zeigt ein Beispielprofil. A, B, C und D wählen von links nach rechts Fire TV, Licht, Switch Lock Pro und Braumeister. Der Name des Schloss-Modus muss zur Option im eigenen Dropdown passen. Die Displayanzeige in der Abbildung dient der Illustration.

| Physische Taste | `key_code` im abgebildeten Profil | Aktion im Modus Braumeister |
| --- | --- | --- |
| ON | 116 | Bei Steckdosenstatus `off` einschalten |
| OFF | 142 | Bei Steckdosenstatus `on` ausschalten |
| Hoch / Runter | 103 / 108 | Rezept wechseln oder Temperatur ändern |
| OK | 353 | Menü öffnen, Rezept auswählen oder Temperatur bestätigen |
| Zurück | 158 | Menü verlassen oder Eingabe abbrechen |

Die Braumeister-Vorlage reagiert auf `key_down`. Bei einem erneuten Druck auf ON oder OFF im bereits erreichten Zustand entfällt der Schaltaufruf. OFF wurde im abgebildeten Profil auf dem HID-Eingang `Consumer Control` gemessen. Prüfe die Codes bei abweichender Belegung in den HA-Ereignissen.

## 6. Zustandsabhaengige Steuerung (Beispiel: Speidel Braumeister)
Fuer Geraete mit kontextabhaengigen Display-Tasten (wie den Speidel Braumeister ueber `braumeister_menu.navigate`) wertet die Automation zusaetzlich das Attribut `display_state_code` des Schritt-Sensors aus und ordnet die 4 Navigationstasten (Zurueck, Runter, Hoch, OK) je nach aktueller Menueseite dynamisch zu.

- Ersetze in der Vorlage `SwitchBot_XXXX` und die Beispiel-Entitäten für Schrittsensor und Steckdose durch die Namen aus deinem System. [Braumeister-Automation](automations/braumeister_remote_example.yaml)
- Für die Menünavigation müssen der Gerätestatus frisch, die Displayseite passend und Pumpe und Heizung aus sein.

## 7. Ausblick: Custom Display Firmware & Home Assistant Add-on

> **Experimentelle Roadmap:** Die bestehende lokale HID-Steuerung bleibt unverändert nutzbar. Custom-Firmware und Add-on sind noch nicht veröffentlicht.

Ziel ist eine eigene Display-/DSP-Firmware mit individuellen Icons, Menüs und Geräteprofilen sowie perspektivisch bidirektionaler Live-Telemetrie aus Home Assistant. Die originale ARM-Firmware soll zunächst erhalten bleiben.

### Inspiration und Zusammenarbeit

Das unabhängige Projekt **Almost Universal** demonstriert laut Entwickler eigene Display-Menüs und lokale HA-Steuerung mittels modifizierter DSP-Firmware. Der drahtlose Firmware-Transfer und die Recovery-Funktion sollen untersucht werden. Eine Zusammenarbeit wird angestrebt, ist jedoch noch nicht vereinbart.

- [Almost Universal – Reddit](https://www.reddit.com/r/TrySwitchBot/s/ChKCeHS7XC)
- [Almost Universal – Part 2](https://www.reddit.com/r/TrySwitchBot/comments/1y1n331/making_that_stupid_universal_remote_actually/)
- [Offizielle SwitchBot Firmware Recovery](https://support.switch-bot.com/hc/en-us/articles/25438735905943-How-to-Recover-the-Firmware-of-SwitchBot-Universal-Remote)

Der direkte GitHub-Link zu Almost Universal ist noch zu verifizieren. Vor Übernahme fremder Quellen und Ressourcen werden Lizenz und Herkunft geprüft. Dieses Vorhaben ist unabhängig von SwitchBot und Almost Universal.

### Zielarchitektur

```mermaid
flowchart TD
    subgraph Remote["SwitchBot Universal Remote"]
        ARM["Original ARM Firmware<br/>Bluetooth und Recovery"]
        DSP["Geplante Custom DSP Firmware<br/>Display, Icons und Menüs"]
        ARM --- DSP
    end
    subgraph Pi["Raspberry Pi 5 · Home Assistant OS"]
        BT["BlueZ / integriertes Bluetooth"]
        HID["Keyboard Remote · bestehend"]
        Manager["SwitchBot Remote Manager<br/>geplantes HA Add-on"]
        HA["Home Assistant<br/>Automationen und Entitäten"]
        BT --> HID --> HA
        BT --- Manager
        HA -. "Geplante Telemetrie" .-> Manager
    end
    ARM -->|Bluetooth Classic HID| BT
    Manager -. "OTA / Statuskanal zu validieren" .-> ARM
    HA --> TV["Fire TV"]
    HA --> Light["Licht"]
    HA --> Lock["Switch Lock Pro"]
    HA --> Companion["Braumeister Menu Companion"]
    Companion --> Bridge["Braumeister Bridge"]
    Bridge --> Brew["Speidel Braumeister"]
```

HID-Kompatibilität mit der neuen Firmware, OTA-Transport und gemeinsame Adapter-Nutzung unter HAOS sind noch zu validieren.

### Display-Konzept: Braumeister Live View

```mermaid
flowchart TD
    subgraph Display["Display-Mockup · Beispieldaten"]
        Header["BRAUMEISTER 20L PLUS"]
        Temp["63.2 °C · Soll 63.0 °C"]
        Step["Maischen · Restzeit 18:42"]
        Status["Pumpe: AN · Heizung: AN"]
        Header --- Temp --- Step --- Status
        Status --- Modes["A: TV · B: Licht · C: Schloss · D: Brew"]
    end
    subgraph Keys["Physische Navigation"]
        Up["▲ Hoch"] --- OK["OK"] --- Down["▼ Runter"]
        Back["Zurück"]
    end
    Keys --> Display
```

Die Werte sind illustrative Beispieldaten. Geplant sind frei konfigurierbare Profile, statische Menüs und später Live-Telemetrie. Veraltete Daten und Verbindungsverluste müssen eindeutig erkennbar sein. Bestehende Sicherheitsprüfungen und Bestätigungen des Braumeister Menu Companion bleiben unverändert.

### Geplantes HA Add-on: SwitchBot Remote Manager

Das Add-on soll zunächst auf Raspberry Pi 5 / HAOS (aarch64) laufen. Python und BlueZ sind Kandidaten; Bleak wird geprüft, sofern der OTA-Transport BLE verwendet. Ein zusätzlicher Dongle ist zunächst nicht vorgesehen. Veröffentlichung über ein separates HA-Add-on-Repository (Arbeitstitel `ha-switchbot-remote-manager`), nicht über HACS.

```mermaid
flowchart TD
    UI["Remote Manager · geplantes Webinterface"]
    UI --> Scan["Geräte suchen und identifizieren"]
    UI --> Inspect["Firmware und Hardware prüfen"]
    UI --> Resources["Icons und Menüprofile verwalten"]
    UI --> Update["Firmware installieren / Original wiederherstellen"]
    UI --> Logs["Diagnose und Fortschritt"]
    Update --> Check{"Kompatibilität, Integrität und Recovery geprüft?"}
    Check -->|Nein| Abort["Kein Schreibzugriff"]
    Check -->|Ja| Confirm["Explizite Benutzerbestätigung"]
    Confirm --> OTA["Exklusiver OTA-Vorgang"]
    OTA --> Verify["Neustart und Funktionsprüfung"]
    Verify -->|Fehler| Recovery["Dokumentierter Recovery-Pfad"]
```

Firmware-Backup nur bei verifiziertem Auslesepfad; andernfalls rechtmäßig verfügbare passende Original-Images und Recovery-Anleitungen verwenden. Keine automatischen Updates und kein Flashen im laufenden Braubetrieb. Hardware-Revision, Version, Herkunft und Integrität der Firmware müssen geprüft werden.

### Entwicklungs-Roadmap

| Phase | Ziel | Status |
| --- | --- | --- |
| 0010 | Almost Universal, Lizenz, Firmware-Architektur und OTA-Protokoll untersuchen | Geplant |
| 0020 | Read-only Bluetooth-Scanner auf Raspberry Pi 5; Adapterzugriff unter HAOS prüfen | Geplant |
| 0030 | Geräteidentifikation, Hardware-Revision und Firmware-Version erfassen | Geplant |
| 0040 | Firmware-Format, Integrität und Recovery auf separatem Testgerät validieren | Geplant |
| 0050 | Python OTA-Uploader mit expliziter Freigabe und Funktionsprüfung | Geplant |
| 0060 | HA Add-on mit minimalen Berechtigungen und reproduzierbarem Build | Geplant |
| 0070 | Lokales Webinterface, Diagnose und dokumentierte Beta-Veröffentlichung | Geplant |
| 0080 | Eigene DSP-Display-Ressourcen und Menüprofile entwickeln | Geplant |
| 0090 | Bidirektionalen Transport für HA-Zustände untersuchen | Geplant |
| 0100 | Live-Telemetrie, Menüeditor und generische Geräteprofile | Geplant |

**ULTRA KISS:** Erst Read-only, dann verifizierter Recovery-Pfad, anschließend OTA und Add-on. Eine zweite Fernbedienung dient als Entwicklungsgerät; die produktive HID-Fernbedienung bleibt unverändert. Veröffentlichung erst nach reproduzierbaren Tests, dokumentierter Wiederherstellung und HID-Regressionstests.
