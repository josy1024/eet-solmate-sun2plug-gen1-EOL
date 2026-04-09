# SolConn WebSocket API (Port 9123) — Routenübersicht

Datum: 19. März 2026

Kurz: Diese Datei dokumentiert die WebSocket‑Routen, die über die Sol ↔ SolMate Verbindung (Standardport 9123) verwendet werden. Anfragen sind JSON‑Objekte mit Feldern `id`, `route`, `data`. Antworten haben `id` und entweder `data` oder `error`.

Aufrufformat (Beispiel):

Request:

```
{"id": 1, "route": "live_values", "data": {}}
```

Response (erfolgreich):

```
{"id": 1, "data": {"pv_power": 75.8, "battery_state": 0.42, "inject_power": 28.0, "temperature": 24.0, "timestamp": "2024-03-17T21:33:51"}}
```

Fehlerantwort:

```
{"id": 1, "error": {"type": "BadRequest", "message": "Beschreibung"}}
```

Wichtige Routen (Auswahl, Datei/Ort in Repo in Klammern):

- `live_values` — Liefert aktuelle Messwerte (pv_power, battery_state, inject_power, temperature, timestamp). (siehe `solconn/commonapi.py`)
  - Request: `{"id":N,"route":"live_values","data":{}}`
  - Response: `{"id":N,"data":{...}}`

- `get_api_info` — Beschreibung aller verfügbaren Routen + Beispielpayloads. (siehe `solconn/commonapi.py`)
  - Nützlich zum automatischen Erzeugen von Clients.

- `get_solmate_info` — Version & IP des Geräts. (siehe `solconn/commonapi.py`)
  - Response: `{ "version": ..., "ip": ... }`

- `get_grid_mode` — Liefert Betriebsmodus (`on_grid` / `standby` / `off_grid`). (siehe `solconn/commonapi.py`)

- `get_user_settings` — Liefert gespeicherte User‑Settings (Nickname, CountryCode, PostCode, updated_at). (siehe `solconn/commonapi.py`)

- `get_injection_settings` — Liefert aktuelle Injektions‑Konfiguration (min/max/minBattery%). (siehe `solconn/commonapi.py`)

- `set_user_minimum_injection`, `set_user_maximum_injection`, `set_user_minimum_battery_percentage` — Schreibrouten zur Konfiguration (Validierung im Code vorhanden). (siehe `solconn/commonapi.py`)

- `rest_api_request` — Proxy, der lokale REST‑API‑Aufrufe an `http://127.0.0.1:5825` weiterleitet (GET/POST/DELETE). (siehe `solconn/commonapi.py`)
  - Beispiel Request Data: `{"api_route":"/v1/status","request_type":"get","request_data":{}}`

- Boost / Profile Routen:
  - `get_boost_injection`, `set_boost_injection`
  - `get_injection_profiles`, `set_injection_profiles`, `apply_injection_profile`
  (siehe `solconn/commonapi.py`, `get_api_info` Beispiele)

Server-initiierte / Admin‑Routen (auf Serverseite implementiert):

- `recent_logs` — (Server → SolMate) liefert neue Log‑Einträge; verwendet vom zentralen Sol‑Server. (siehe `solconn/main.py`)

- `sync_user_settings` — Sync von Benutzereinstellungen (Server → SolMate). (siehe `solconn/main.py`)

- `sync_version_data` — Server fragt Versions‑ und Distro‑Info vom Gerät ab. (siehe `solconn/main.py`)

- `run_test` — Führt lokale Tests auf dem Gerät aus (Server kann Tests triggern). (siehe `solconn/main.py`)

Weitere Hinweise:

- Protokollformat: Jede Nachricht hat einen eindeutigen `id`‑Wert als Korrelations‑Token; Antworten verwenden denselben `id`.
- Authentifizierung: Nach Verbindungsaufbau sendet das Gerät Auth‑Payload (sernum + signature). Server antwortet mit `auth_success` oder nicht; viele Routen erfordern Authentifizierung. (siehe `solconn/main.py`, `SolConn.authenticate`)
- Implementierung: Routen werden über den `@route()`‑Decorator registriert; der Handler ruft die jeweilige Methode und serialisiert die Antwort. (siehe `solconn/sol_communication/utils.py` und `solconn/sol_communication/connection.py`)
- Testing: In `solconn/sol_communication/apitests/` gibt es Tests, die Verbindungen zu Ports 9123/9124 nutzen; nützlich als Beispiele.
