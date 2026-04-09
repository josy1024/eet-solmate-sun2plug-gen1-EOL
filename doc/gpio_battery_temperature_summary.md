# GPIO, Temperatur- und Batterie-Übersicht (Sun2Plug)

Datum: 18. März 2026

Kurz: Diese Datei fasst alle im Repo gefundenen Informationen zu GPIO-Steuerungen, Temperatursensoren und Batterie-/BMS-relevanten Punkten zusammen (Pins, Dateien, Bibliotheken, Storage-Keys, Dienste, Empfehlungen).

---

## 1) Zusammenfassung der wichtigsten GPIO-Funktionen

- Shutdown-Input: Hardware-Eingang überwacht Pin-Event zum sicheren Herunterfahren.
  - Datei: [general/gpioshutdown.py](general/gpioshutdown.py#L1-L40)
  - Pin: BCM 24 (Rising Edge → `shutdown()`)

- Inverter-Relais (Netzeinspeisung): Relais wird per GPIO geschaltet (Ein/Aus) und beeinflusst Lade-/Entladeverhalten.
  - Datei: [components/v1/inverter.py](components/v1/inverter.py#L1-L80)
  - Default-Relay-Pin: BCM 5 (Parameter `relay_pin=5`), `gpio.output(relay_pin, True/False)`
  - P0..P7 → BCM mapping: P0=17, P1=18, P2=27, P3=22, P4=23, P5=24, P6=25, P7=4 (Hinweis: mehrere GPIOs möglich)

- OneButton UI (Button & LEDs): Button-Interrupt + LED-Enable per GPIO; LED-Frames via I²C über `pigpio`.
  - Dateien: [components/v1/i2cinterface.py](components/v1/i2cinterface.py#L1-L80), [components/v1/i2conebuttonui.py](components/v1/i2conebuttonui.py#L1-L80), [caseui/onebuttonUI.py](caseui/onebuttonUI.py#L1-L60)
  - `BUTTON_PIN` = BCM 17 (Input, event detect)
  - `ENABLE_PIN` = BCM 27 (Output, LED enable)
  - I²C über `pigpio.pi()` + `i2c_open` (gemanagt in `i2cinterface`)

- NetDetection (Verbrauchs-Mess-Hardware): liest digitale Eingangsbits per RPi.GPIO und benutzt `pigpio` für I²C-Kommandos an NetD.
  - Datei: [components/v1/netdetection_i2c.py](components/v1/netdetection_i2c.py#L1-L140)
  - `pins_in_order` werden als Input-Pins gesetzt (variabel, abhängig von Hardware-Setup)
  - `pigpio` für i2c_write_block_data / i2c_read_device zur NetD-Kommunikation

- TopBand BMS Flash Sequenz: GPIO toggelt Baudrate-Umschalt-Pin beim Flashing.
  - Datei: [firmware/topband/TB_flasher.py](firmware/topband/TB_flasher.py#L1-L140)
  - `BAUD_CHANGE_PIN` = BCM 6 (Output, HIGH/LOW zum Wechseln der seriellen Baudrate)

- Utility / Tasks: `tasks/solmate/control.py` nutzt Relay-Pins (z.B. `relay_pins = [5]`) für Blink/Identify.

---

## 2) Temperatursensorik (cold environment tracking)

- Primäre Sensorarten im Code: I²C-Sensoren `LM75` und `TC74` (keine DS18B20/OneWire im Hauptrepo gefunden).
  - Implementierung: [components/v1/sensors.py](components/v1/sensors.py#L1-L120)
  - Anbindung: `smbus` (SMBus/I²C bus 1)
  - SensorControl wird in `invertercontrol.controller` mit Adresslisten initialisiert: `storage["invctl.LM75SensorAddresses"]`, `storage["invctl.TC74SensorAddresses"]` (lesbar in Storage/Environment).
  - `get_temperature_lm75()` liefert halbe-Grad-Auflösung, `get_temperature_tc74()` liefert Byte.

- Batterieinterne Temperaturen: TopBand-BMS liefert Temperaturen im `get_info()`-Payload: `temperatures` (in Kelvin) — Datei: [components/v1/battery_topband.py](components/v1/battery_topband.py#L1-L220)

- Nutzung in Logik: `general/chemist.py` und `invertercontrol.controller` verwenden Temperatur als Eingangsgröße (z.B. SOC/OCV-Modelle und LowTempHandlingOperation).
  - Datei: [general/chemist.py](general/chemist.py#L1-L120) (Temperaturvariablen in Batterie-Modellen)

---

## 3) Batterie / BMS (GPIO-relevante Aspekte & Kommunikation)

- BMS-Kommunikation: primär seriell (RS-485/UART) über `components/v1/rs485` und `serial`-API.
  - Dateien: [components/v1/battery.py](components/v1/battery.py#L1-L80), [components/v1/battery_topband.py](components/v1/battery_topband.py#L1-L220)

- GPIO-Nutzung im BMS-Kontext:
  - `BAUD_CHANGE_PIN` (BCM 6) beim TopBand-Flasher zum Wechseln der seriellen Baudrate (Flash-Mode).
  - Relaissteuerung (BCM 5 standard) beeinflusst Ladevorgänge/Netzeinspeisung → indirekt Battery management (Inverter steuert Ladezustand).

- BMS-Parameter & Einstellungen: viele BMS-Parameter werden per RS485 gelesen/geschrieben (z.B. UV/OV/Temp-Limits) — siehe `PARAM_LIST` und `STANDARD_PARAM` in `components/v1/battery.py`.

- Kapazitätsmanagement: `tools/battery_capacity_manager.py` berechnet real nutzbare Kapazität aus SOH-Einträgen und speichert Ergebnisse in Storage.
  - Datei: [tools/battery_capacity_manager.py](tools/battery_capacity_manager.py#L1-L200)
  - Storage-Key: `battery.capacity` (siehe Konstanten im Manager)

---

## 4) Dienste, Bibliotheken und Runtime

- GPIO-Bibliotheken:
  - `RPi.GPIO` für direkte Pin-Manipulation (setmode, setup, input, output, add_event_detect)
  - `pigpio` als Daemon (`pigpiod`) + Python-API für I²C-Operationen und erweitertes GPIO-Verhalten
  - `smbus` (I²C) für LM75/TC74
  - `serial` / `RS485`-Wrapper für BMS

- Systemd / Services:
  - `invertercontrol/pigpio.service` → startet `pigpiod` (`ExecStart=/usr/bin/pigpiod`) (siehe Datei)
  - Es existiert ein `pigpio_service_controller.service` (im Repo referenziert) für Orchestrierung
  - Cron-Einträge (general/s2p_crontabs) versuchen `pigpio_service_controller.service` regelmäßig zu starten/restarten

---

## 5) Wichtige Storage / Environment Keys

- `invctl.LM75SensorAddresses` — Liste LM75 I²C-Adressen
- `invctl.TC74SensorAddresses` — Liste TC74 I²C-Adressen
- `invctl.BatteryPackAddress` — BMS Pack Address
- `invctl.InverterAddress` — Inverter (RS485) Address
- `user.injection.*` — user injection schedules/settings (werden von Controller genutzt)
- `bms.fw_update_step` — State für TB flasher
- `battery.capacity` — gespeicherte berechnete reale Kapazität

---

## 6) Konkrete GPIO-Pin-Liste (gefunden)

- BCM 24 — Shutdown Input (general/gpioshutdown.py)
- BCM 5 — Default Inverter Relay (components/v1/inverter.py, tasks/solmate/control.py)
- BCM 6 — TopBand BAUD_CHANGE_PIN (firmware/topband/TB_flasher.py)
- BCM 17 — UI BUTTON_PIN (components/v1/i2cinterface.py / i2conebuttonui)
- BCM 27 — UI ENABLE_PIN (components/v1/i2cinterface.py)
- BCM 18, 22, 23, 24, 25, 4 — werden als mögliche Relais/GPIOs in `inverter.py` P0..P7 Mappings erwähnt
- Variable pins — NetDetection nimmt `pins_in_order` als Eingangs-Pin-Liste (components/v1/netdetection_i2c.py)

---

## 7) Relevante Dateien (Schnellreferenz)

- [general/gpioshutdown.py](general/gpioshutdown.py#L1-L40)
- [components/v1/inverter.py](components/v1/inverter.py#L1-L420)
- [components/v1/sensors.py](components/v1/sensors.py#L1-L140)
- [components/v1/netdetection_i2c.py](components/v1/netdetection_i2c.py#L1-L240)
- [components/v1/i2cinterface.py](components/v1/i2cinterface.py#L1-L240)
- [components/v1/i2conebuttonui.py](components/v1/i2conebuttonui.py#L1-L260)
- [components/v1/battery.py](components/v1/battery.py#L1-L400)
- [components/v1/battery_topband.py](components/v1/battery_topband.py#L1-L400)
- [invertercontrol/controller.py](invertercontrol/controller.py#L1-L420)
- [firmware/topband/TB_flasher.py](firmware/topband/TB_flasher.py#L1-L160)
- [tools/battery_capacity_manager.py](tools/battery_capacity_manager.py#L1-L200)

---
