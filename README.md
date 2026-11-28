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

## 6. Zustandsabhaengige Steuerung (Beispiel: Speidel Braumeister)
Fuer Geraete mit kontextabhaengigen Display-Tasten (wie den Speidel Braumeister ueber `braumeister_menu.navigate`) wertet die Automation zusaetzlich das Attribut `display_state_code` des Schritt-Sensors aus und ordnet die 4 Navigationstasten (Zurueck, Runter, Hoch, OK) je nach aktueller Menueseite dynamisch zu.

- Siehe Vorlage: `automations/braumeister_remote_example.yaml`
- Voraussetzungen fuer die Braumeister-Steuerung: frische Telemetriedaten, ausgeschaltete Aktoren (Pumpe/Heizung) sowie Administrator-Kontext bei manueller Aktor-Steuerung (`braumeister_menu.set_actuator`).

