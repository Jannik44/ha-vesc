# Changelog

## 1.0.2
- Build: `build.yaml` entfernt (vom Supervisor als veraltet gemeldet), Multi-Arch-Basisimage `ghcr.io/home-assistant/base:3.24`, Go wird direkt für die Zielarchitektur kompiliert
- `armv7` entfällt (von Home Assistant nicht mehr unterstützt, kein Basisimage mehr)

## 1.0.1
- Fix: SUPERVISOR_TOKEN fehlte (s6-Init hat die Umgebung geleert) – Add-on startet das Programm jetzt direkt
- Kein Absturz-Loop mehr, wenn Home Assistant nicht erreichbar ist (neuer Versuch alle 30 s)

## 1.0.0
- Erste Version: Akkuspannung, Ladestand, ESC- und Motortemperatur per MQTT-Discovery (Fallback REST-API)
