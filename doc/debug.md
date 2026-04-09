# Debug / Laufzeit-Status & Logs

Datum: 18. März 2026

Kurz: Praktische Befehle zum Prüfen und Debuggen von Services, Prozessen und Logdateien auf einem SolMate-System.

---

## Service-Status (systemd)

- Status anzeigen (inkl. letzter Logs):

```bash
sudo systemctl status <service>.service
```

- Nur aktiv prüfen / aktiviert prüfen:

```bash
systemctl is-active <service>.service
systemctl is-enabled <service>.service
```

- Service starten / stoppen / neu starten:

```bash
sudo systemctl start <service>.service
sudo systemctl stop <service>.service
sudo systemctl restart <service>.service
```

## Journal (systemd logs)

- Live-Stream der Logs eines Services:

```bash
sudo journalctl -u <service>.service -f
```

- Letzte N Zeilen eines Services:

```bash
sudo journalctl -u <service>.service -n 200
```

- Logs seit letztem Boot zeigen (Fehlerlevel nur):

```bash
sudo journalctl -b -p err
```

## Dateibasierte Logs (Sun2Plug)

- Standard-Log-Verzeichnis des Projekts: `/var/log/sun2plug/`

- Live-View aller Sun2Plug-Logs:

```bash
sudo tail -f /var/log/sun2plug/*.log
```

- Letzte 200 Zeilen einer spezifischen Log-Datei:

```bash
sudo tail -n 200 /var/log/sun2plug/onebuttonUI.log
```

- Nach Fehlern suchen:

```bash
sudo grep -i error /var/log/sun2plug/*.log | tail -n 200
```

## Prozesse & Ports

- Prozesse suchen (Python-Beispiele):

```bash
ps aux | grep -i sun2plug
pgrep -a -f invertercontrol
```

- Offene Ports prüfen (wo relevant):

```bash
sudo ss -ltnp | grep python
```

## Direktes Starten (Entwicklung)

Zum Debuggen in foreground kannst du das Script direkt starten, dann siehst du stdout/stderr:

```bash
python3 /usr/lib/sun2plug/components/v1/inverter.py
# oder
python3 /usr/lib/sun2plug/caseui/onebuttonUI.py
```

(Beende mit Ctrl-C; für Logs in Services bevorzugt systemd + journalctl.)

## Kombinierte Fehleranalyse-Beispiele

- Wenn ein Service nicht startet, hole Status + letzten Journal-Output:

```bash
sudo systemctl status invertercontrol.service
sudo journalctl -u invertercontrol.service -n 200 --no-pager
```

- Suche nach Ausnahmen im Journal:

```bash
sudo journalctl -u invertercontrol.service | grep -i exception -C 3
```

- Prüfe, ob `pigpiod` läuft (wichtig für GPIO/I2C via pigpio):

```bash
systemctl is-active pigpiod.service
sudo journalctl -u pigpiod.service -n 200
```

## Troubleshooting-Hinweise

- Dateiberechtigungen: Logs liegen unter `/var/log/sun2plug/` — prüfe Berechtigungen für den User, der Services ausführt.
- DB-Lock (sqlite): Wenn Services "database is locked" melden, vermeide gleichzeitige DB-Zugriffe aus mehreren Threads/Prozessen oder aktiviere WAL-mode.
- pigpio: Manche Komponenten nutzen `pigpio.pi()` — stelle sicher, dass `pigpiod` läuft bevor dependent services starten.
- Hardware-spezifische Fehler (GPIO/Serial): Prüfe Verbindungen, serielle Ports (`/dev/ttyAMA0`, `/dev/ttyAMA1`) und evtl. Baud-Umschalt-Pins (z.B. TopBand flasher).
