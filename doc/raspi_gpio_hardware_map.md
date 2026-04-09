# Raspberry Pi GPIO Hardware Map

Datum: 18. März 2026

Kurz: Liste aller GPIO-Pins, die im Repository als mit Hardware verbunden oder verwendet identifiziert wurden. Jeder Eintrag zeigt BCM-Nummer, Zweck / angeschlossene Hardware, und Quell-Referenz.

---

## Übersicht (BCM pin → angeschlossen an)

- BCM 24 (Physical Pin 18) — Shutdown Input
  - Angeschlossen an: Hardware-Schalter zur Systemabschaltung (Rising edge → Shutdown)
  - Datei: [general/gpioshutdown.py](general/gpioshutdown.py#L1-L40)

- BCM 5 (Physical Pin 29) — Inverter Relay (Standard)
  - Angeschlossen an: Relais, das Einspeisung/Netz-Relais schaltet (Inverter)
  - Dateien: [components/v1/inverter.py](components/v1/inverter.py#L1-L80), [tasks/solmate/control.py](tasks/solmate/control.py#L1-L80)
  - Hinweis: `relay_pin` default = 5, `gpio.output(relay_pin, True/False)` steuert das Relais.

- BCM 6 (Physical Pin 31) — TopBand BAUD_CHANGE_PIN (FW-Flash)
  - Angeschlossen an: Hardware-Pin, der serielle Baudrate umschaltet (Flash-Bridge / BMS)
  - Datei: [firmware/topband/TB_flasher.py](firmware/topband/TB_flasher.py#L1-L140)

- BCM 17 (Physical Pin 11) — UI Button (Input)
  - Angeschlossen an: OneButton UI (Knopf), Interrupt/Event-Detection
  - Dateien: [components/v1/i2cinterface.py](components/v1/i2cinterface.py#L1-L80), [components/v1/i2conebuttonui.py](components/v1/i2conebuttonui.py#L1-L80)
  - Symbol: `BUTTON_PIN = 17`

- BCM 27 (Physical Pin 13) — UI LED Enable (Output)
  - Angeschlossen an: Enable/Power für LED-Controller des OneButton UI
  - Datei: [components/v1/i2cinterface.py](components/v1/i2cinterface.py#L1-L120)
  - Symbol: `ENABLE_PIN = 27`

- BCM 18 (Physical Pin 12), 22 (15), 23 (16), 24 (18), 25 (22), 4 (7) — mögliche Relais/GPIOs (P0..P7 mapping)
  - Kontext: `components/v1/inverter.py` beschreibt P0..P7 → BCM mapping:
    - P0 = BCM 17 (Physical Pin 11)
    - P1 = BCM 18 (Physical Pin 12)
    - P2 = BCM 27 (Physical Pin 13)
    - P3 = BCM 22 (Physical Pin 15)
    - P4 = BCM 23 (Physical Pin 16)
    - P5 = BCM 24 (Physical Pin 18)
    - P6 = BCM 25 (Physical Pin 22)
    - P7 = BCM 4 (Physical Pin 7)
  - Datei: [components/v1/inverter.py](components/v1/inverter.py#L1-L80)
  - Hinweis: Mapping zeigt welche Board-Outputs/Port-Pins für Relais/Schaltsignale vorgesehen sein können.

- Variable GPIOs — NetDetection Input Pins
  - Angeschlossen an: NetDetection Digital Inputs (NetD Hardware)
  - Datei: [components/v1/netdetection_i2c.py](components/v1/netdetection_i2c.py#L1-L140)
  - Hinweis: Konstruktor nimmt `pins_in_order` (Liste, highest bit first). Diese Pins sind hardwareabhängig und werden beim Erzeugen des `NetDetection`-Objekts gesetzt.

---

## Weitere relevante Interfaces (nicht reine GPIO, aber hardware-relevant)

- pigpio (Daemon `pigpiod`) — wird als Service verwendet für I²C via pigpio-API und erweitertes GPIO-Handling.
  - Service-Unit: [invertercontrol/pigpio.service](invertercontrol/pigpio.service#L1-L20)
  - Verwendung in Code: `pigpio.pi()` in `components/v1/i2cinterface.py` und `components/v1/netdetection_i2c.py`.

- I²C via `smbus` — LM75/TC74 Temperatursensoren (I²C devices, bus 1)
  - Datei: [components/v1/sensors.py](components/v1/sensors.py#L1-L120)

- RS485 / UART — BMS-Kommunikation (TopBand / Narada) über Serial/RS485 (nicht GPIO-Pins direkt, außer Baud-Change-Pin)
  - Dateien: [components/v1/battery.py](components/v1/battery.py#L1-L120), [components/v1/battery_topband.py](components/v1/battery_topband.py#L1-L220)

---

## Hinweise & Empfehlungen

- Pull-ups / Pull-downs: Für Eingangs-Pins (z.B. Shutdown, BUTTON_PIN) prüfen, ob externes Pull‑Resistor vorhanden ist; falls nicht, intern setzen (RPi.GPIO `pull_up_down=gpio.PUD_UP`/`PUD_DOWN`) — Code verwendet teils keine explizite pull-Konfiguration, also Hardware-Design prüfen.

- NetDetection-Pins: `pins_in_order` sind hardware-spezifisch — dokumentiere die tatsächliche Verdrahtung auf dem Board/NetD-Connector.

- Test-Skript: Ich kann ein kleines Skript erzeugen, das jeden hier gelisteten GPIO prüft (Input read / Output toggle) und I²C-Temperaturen ausliest. Soll ich das hinzufügen?

---

## Fundorte (Schnellreferenz)

- `general/gpioshutdown.py` — Shutdown pin
- `components/v1/inverter.py` — Inverter / relay mapping
- `components/v1/i2cinterface.py` — UI pins (Button/Enable) + pigpio i2c
- `components/v1/i2conebuttonui.py` — OneButton UI
- `components/v1/netdetection_i2c.py` — NetD inputs + pigpio i2c
- `components/v1/sensors.py` — LM75/TC74 I2C temperature sensors
- `firmware/topband/TB_flasher.py` — BAUD_CHANGE_PIN for TopBand flashing
- `invertercontrol/pigpio.service` — pigpiod service
