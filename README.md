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
Notiere die Namen `SwitchBot_XXXX Keyboard` und `SwitchBot_XXXX Consumer Control.

## 4. Home Assistant konfigurieren
1. Inhalt aus `configuration_snippet.yaml` in die `configuration.yaml` uebernehmen und `SwitchBot_XXXX` anpassen.
2. Home Assistant neu starten (**Developer tools -> YAML -> Restart**).
3. Unter **Developer tools -> Events** (`keyboard_remote_command_received`) die `key_code`-Werte auslesen.

## 5. Multi-Modus-Steuerung
1. Dropdown-Helfer `input_select.fernbedienung_modus` anlegen.
2. Beispiel-Automation aus `automations/switchbot_remote.yaml` importieren und Entitaeten anpassen.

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
- Für die Menünavigation müssen der Gerätestatus frisch, die Displayseite passend und Pumpe und Heizung aus sein. Die Originalversion `v0.1.0-beta.24` prüft auch für `braumeister_menu.navigate` den HA-Administrator. Für den Tastendruck aus einer Automation wird eine gezielte Berechtigungsfreigabe im Companion benötigt. [Berechtigungsprüfung im Companion](https://github.com/DanielP-1337/braumeister-menu-companion/blob/v0.1.0-beta.24/custom_components/braumeister_menu/__init__.py#L94-L98)

