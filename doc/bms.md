# BMS Communication (Sun2Plug)

Datum: 18. März 2026

Diese Datei dokumentiert alle gefundenen, relevanten Kommunikationsmechanismen, Befehle und Parameter für die Batteriemanagement-Systeme (BMS) im Repository.

## Übersicht — Wo zu finden

- Hauptimplementierung: `components/v1/battery.py`
- TopBand-spezifisch: `components/v1/battery_topband.py`
- Flash/Hardware-Baud-Umschaltung: `firmware/topband/TB_flasher.py` (GPIO `BAUD_CHANGE_PIN`)
- Nutzung in Controller: `invertercontrol/controller.py` (siehe `init_battery()`)
- Kapazitätsmanagement (SOH / Storage): `tools/battery_capacity_manager.py`

## Physikalische/Protokoll-Schicht

- Primärkommunikation zum BMS: seriell über RS-485 / UART (Wrapper `components/v1/rs485.py`, genutzt via `serial`-API).
- Für TopBand: Basisadresse `BASE_ADDR = 38` und ein Pack-Offset (`pack_address` wird zur BASE_ADDR addiert).
- Serial-Parameter (Standard):
  - port: `/dev/ttyAMA0`
  - baudrate: `9600`
  - parity: `serial.PARITY_NONE`
  - stopbits: `serial.STOPBITS_ONE`
  - bytesize: `serial.EIGHTBITS`
  - timeout: `STANDARD_TIMEOUT` (~0.1s)
  (Siehe `BatteryControl.SERIAL_PARAMS` in `battery.py` / `battery_topband.py`)

## Nachricht Aufbau & Prüfsummen

- Anfragen werden mit einem Start-Byte (`HEAD = b"~"`) und End-Byte (`TAIL = b"\r"`) aufgebaut.
- Es gibt Längen-Bytes und Datenfelder; Prüfmechanismus: in `battery.py` wird `_calc_checksum` (einfacher Checksum-Algorithmus) für die Anfragen/Antworten verwendet; in `battery_topband.py` wird `crc16()` genutzt.
- Die Implementierung prüft empfangene Checksummen und wirft `ConnectionError` bei Mismatch.
- Viele Funktionen haben Retry-Wrapper (`@retry(...)`) um temporäre Kommunikationsfehler abzufangen.

## Wichtige Befehle / Commands (TopBand / Narada)

- `CMD` / `CID`-ähnliche Konstanten werden verwendet, um Lesebereiche abzufragen.
- TopBand-spezifisch in `battery_topband.py`:
  - `CMD = b"\x03"` (read data block)
  - `CMD_VENDOR = b"\x11"` (vendor info)
  - `CMD_SLEEPSTATE = b"\x12"` mit Subcommands:
    - `SUBCOMMAND_SLEEPSTATE_SLEEP = b"\x00\xF0"`
    - `SUBCOMMAND_SLEEPSTATE_RESET = b"\x00\xF1"`
    - `SUBCOMMAND_SLEEPSTATE_WAKE = b"\x00\xF2"`
  - `send_cmd(cmd, start_reg, reg_num)` baut Anfrage, sendet über RS485 und prüft CRC/Checksum.

## Parametertabellen (was das BMS erwartet / liefert)

- `PARAM_LIST` / `STANDARD_PARAM` in `battery.py` enthalten viele konfigurierbare BMS-Parameter:
  - Zell- und Pack-OV/UV (z.B. `CELL_OV_Start`, `PACK_UV_Start`)
  - Lade-/Entlade-Strom-Limits (`CHG_OC1_Start`, `DISC_OC1_Start`, ...)
  - Temperatur-Limits (OT/UT):
    - `CHG_OT_START`, `CHG_OT_STOP` (Lade-OverTemp Start/Stop)
    - `DISC_OT_START`, `DISC_OT_STOP` (Entlade-OverTemp Start/Stop)
    - `CHG_UT_START`, `CHG_UT_STOP` (Lade-UnderTemp Start/Stop)
    - `DISC_UT_START`, `DISC_UT_STOP` (Entlade-UnderTemp Start/Stop)
  - Balancing-/Standby-/Sleep-Parameter (`Balance_Start_Vol`, `Standby_Time`, `Sleep_Cell_Vol`, `UV_OFF_Time`, ...)
- Beispielwerte (aus `STANDARD_PARAM`):
  - `CHG_UT_START` = -10.0 °C, `CHG_UT_STOP` = -1.0 °C
  - `DISC_UT_START` = -30.0 °C, `DISC_UT_STOP` = -20.0 °C
  - `CHG_OT_START` = 65.0 °C, `CHG_OT_STOP` = 55.0 °C
  - `DISC_OT_START` = 75.0 °C, `DISC_OT_STOP` = 65.0 °C
  (Diese Werte sind in `components/v1/battery.py` dokumentiert.)

## Lesen von BMS-Informationen

- `get_info()` in `battery_topband.py` liest Rohdatenblöcke, skaliert Werte mit einer `factors`-Liste und liefert ein Dictionary mit z.B.:
  - `pack_voltage`, `voltages` (Zellspannungen), `current`, `soc`, `capacity`, `temperatures` (in Kelvin), `alarms`.
- TopBand liefert mehrere Temperaturwerte; `battery_topband.py` konvertiert Celsius → Kelvin in `temperatures`.

## Schreiben / Konfigurieren des BMS

- `set_param()` existiert für das generische BMS; TopBand überschreibt `set_param()` und gibt zurück, dass TopBand keine Param-Änderungen unterstützt (siehe `components/v1/battery_topband.py`).
- Für bestimmte Betriebszustände (z.B. Fehler-Modus `BMS_READ_ERRORS_PARAMS`) legt das System bei Bedarf alternative Param-Listen an.

## Sleep / Wake Verhalten

- TopBand bietet `set_sleep_state(state)` via `CMD_SLEEPSTATE` Subcommands; dabei kann Batterie in Schlafmodus versetzt werden (sleep) oder geweckt werden (wake/reset).
- Achtung: Wenn BMS in Sleep geht, stoppt ggf. die Kommunikation; Wake kann erfordern, dass externe Spannung anliegt, oder dass Invertercontrol neu gestartet wird (siehe Docstring in `battery_topband.py`).

## TopBand Firmware-Flash / Baud-Umschaltung

- `firmware/topband/TB_flasher.py` toggelt einen GPIO (`BAUD_CHANGE_PIN = 6`) um während eines Flash-Vorgangs die Baudrate des serielle Pfades zwischen 9600 und 19200 zu wechseln.
- Der Flasher benutzt `GPIO.output(BAUD_CHANGE_PIN, HIGH/LOW)` in definierten Sequenzen und sendet Hex-Daten an `/dev/ttyAMA1`.

## Fehlerbehandlung & Robustheit

- Calls sind mit `retry(...)` dekoriert, um Kommunikations-Timeouts zu kompensieren.
- Prüfsummen werden strikt kontrolliert; bei Checksum-Fehlern wird eine `ConnectionError` geworfen.
- Controller prüft beim Initialisieren (`invertercontrol/controller.py`) ob `bms_voltage_errors` existieren (`/var/bms_voltage_errors.txt`) und passt Parameter-Handling an.

## Storage / State

- `bms.fw_update_step` (Storage) hält den Fortschritt des FW-Flashers (siehe `TB_flasher.py`).
- `tools/battery_capacity_manager.py` liest SOH-Einträge aus DB/Storage und speichert berechnete reale Kapazität unter dem Storage-Key `battery.capacity`.

## Wo wird BMS im Laufzeit-Code verwendet?

- `invertercontrol/controller.py` → `init_battery()` instanziiert `BatteryControl(storage["invctl.BatteryPackAddress"])`; anschließend wird `set_param()` aufgerufen (oder TopBand-spez. Logik) und ggf. `set_sleep_state()` verwendet.
- UI/Tests/Flasher rufen Vendor-Info / Flash-Funktionen (`get_vendor_info`, Flasher) auf.

## Hinweise für Entwickler / Integration

- Prüfe vor Änderungen an Parametern immer, ob der Target-BMS (TopBand vs Narada) Param-Set unterstützt (TopBand oft nicht veränderbar).
- Beim Flashen: `BAUD_CHANGE_PIN` muss korrekt hardwareseitig verbunden sein; Sequenz und Timings im Flasher sind wichtig.
- Untere Temperaturgrenzen (`CHG_UT_STOP`, `DISC_UT_STOP`) sind sicherheitskritisch — Software darf diese nicht ohne ausführliche Tests überschreiben.
