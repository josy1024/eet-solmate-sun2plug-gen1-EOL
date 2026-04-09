# Software & Usage Map

Datum: 18. März 2026

Kurz: Übersicht welche externe Bibliotheken im Projekt genutzt werden (common) und welche Codebereiche eindeutig custom / domänenspezifisch sind. Ziel: schnelle Orientierung für Wartung, Tests und Erweiterungen.

---

**1) Wichtige externe Bibliotheken (Common, wo verwendet)**

- `RPi.GPIO`
  - Verwendung: direkte GPIO-Steuerung (Inputs/Outputs, Event-Detection).
  - Beispiele: `components/v1/inverter.py`, `components/v1/i2conebuttonui.py`, `general/gpioshutdown.py`, `firmware/topband/TB_flasher.py`.

- `pigpio` (Daemon `pigpiod` + Python-API)
  - Verwendung: I²C via pigpio API, robustere GPIO-Funktionen, I2C-Handles.
  - Beispiele: `components/v1/i2cinterface.py`, `components/v1/netdetection_i2c.py`.

- `smbus` (SMBus/I2C)
  - Verwendung: Anbindung einfacher I²C-Temperatursensoren (LM75/TC74).
  - Beispiele: `components/v1/sensors.py`.

- `pyserial` / Serial
  - Verwendung: serielle Kommunikation zu BMS / Flashern / RS485 (via RS485 wrapper).
  - Beispiele: `components/v1/battery_topband.py`, `firmware/topband/TB_flasher.py`.

- `SQLAlchemy` / `alembic`
  - Verwendung: relationales Logging / DB-Modelle und Migrationen.
  - Beispiele: `database/*`, `invertercontrol/dbcontrol.py`, `firmware/flasher/check_mpp_update.py`.

- `Flask`, `FastAPI`, `uvicorn`, `websockets`, `requests`, `aiohttp`
  - Verwendung: Webinterface, API, websocket communication and HTTP client calls.
  - Beispiele: `webinterface/*`, `restapi/*`, `websocket` usage in several modules.

- `numpy`, `scipy`, `matplotlib`
  - Verwendung: Simulationen, modelling, visualization and numeric processing (chemist, meeter simulation).
  - Beispiele: `general/chemist.py`, `meeter/virtualHardware/*`, `meeter/simulationEnvironment/visualization.py`.

- `PyYAML`
  - Verwendung: environment and config parsing.
  - Beispiele: `general/environment.py`, `components/v1/battery.py` (param files).

- `psutil`, `redis`, `sentry-sdk`
  - Verwendung: system monitoring, caching/IPC, error reporting.
  - Beispiele: `general/load_logger`, `general/storage` uses redis backend.

- `pigpio` (packaged in dev-requirements), `fake-rpi-plus` in dev for testing hardware dependent code.

---

**2) Custom / domain-specific components (highly custom)**

Diese Module sind Domain‑logik für SolMate (PV injection, BMS, NetDetection, Inverter control). Sie sind projekt-spezifisch und enthalten viele hardware-/protocol-Implementierungen.

- `components/` — Hardware-Adapters & device drivers
  - `components/v1/inverter.py`: Inverter protocol + relay GPIO handling + injection control wrapper.
  - `components/v1/battery.py`: generisches BMS protocol & param lists (Narada style).
  - `components/v1/battery_topband.py`: TopBand BMS specifics (RS485 framing, CRC16, sleep/wake commands, vendor info).
  - `components/v1/rs485.py`: RS485 wrapper (serial handling + retries) — custom comms wrapper.
  - `components/v1/netdetection_i2c.py`: NetD communication (digital GPIO reading + I2C pigpio commands) — custom protocol.
  - `components/v1/i2cinterface.py`, `i2conebuttonui.py`: I2C UI protocol and button/LED handling via pigpio and GPIO interrupts.
  - `components/v*/pcmcommunicator` and other v2 modules: hardware-specific, versioned implementations.

- `invertercontrol/` — Core control logic
  - `controller.py`, `operation_logics/` — the decision layer for injection, charging, battery handling, shutdown policies, low-temp handling, operation modes. Heavy domain logic, interacts with BMS, NetD and Inverter components.

- `general/` — shared domain services
  - `chemist.py`, `physicist.py`: battery models, OCV/SOC estimation, thermal/ageing models — numerical models specific to battery behaviour.
  - `storage.py`, `environment.py`: configuration & storage helpers (may wrap redis/sqlite) — repo-specific.

- `firmware/` — tools & flasher utilities
  - `firmware/topband/TB_flasher.py`, `firmware/flasher/*` — custom flashing sequences and hardware toggles (GPIO BAUD_CHANGE_PIN).

- `tasks/` — `invoke` tasks for image setup, hardware tests and maintenance. Custom orchestrations.

- `tools/` — helpers like `battery_capacity_manager.py` (SOH based capacity calc) — domain-specific utilities.

- `webinterface/`, `restapi/` — UI/API glue, mostly using standard frameworks (Flask/FastAPI) but strongly coupled to the domain models and storage.

---

**3) Helpers / Testing / Build**

- `debian/*` packaging files and `postinst` scripts — system integration and service units (systemd). Project-specific packaging.
- `tests/` and `tests/hardware_test/*` — many hardware integration tests; `fake-rpi-plus` used in dev for unit tests requiring GPIO.
- `pyinstaller` usage (packaging for device binaries) — custom bundling steps in `debian` packaging.

---

**4) Which parts are safe to reuse vs must be adapted?**

- Reusable / standard parts:
  - Use of `RPi.GPIO`, `pigpio`, `pyserial`, `SQLAlchemy`, `Flask/FastAPI`, `numpy` etc. — these are standard and can be reused with usual dependency management.
  - RS485/serial primitives can be reused but consider concurrency/timeouts for your platform.

- Must-adapt / highly-custom:
  - `components/*` drivers (inverter, battery, netd) — implement/expect specific hardware protocols and addresses; do not reuse without validating hardware compatibility.
  - `general/chemist.py` & `physicist.py` models — domain-tuned for SolMate battery/inverter characteristics; reuse only if domain matches.
  - `invertercontrol/*` logic — project-specific policies for injection, shutdown and optimization.
  - `firmware/*` flasher sequences — hardware-specific GPIO toggles & serial ports.

---

**5) Quick file-map (major areas and examples)**

- Hardware / drivers: `components/v1/*`, `components/v2/*`
- Control logic: `invertercontrol/*`
- Models & helpers: `general/*` (`chemist.py`, `physicist.py`, `environment.py`, `storage.py`)
- Firmware & flashers: `firmware/*`
- CLI tasks: `tasks/*` (invoke)
- Web/API/UI: `webinterface/*`, `restapi/*`
- Tools & scripts: `tools/*`
- Packaging: `debian/*`

---
