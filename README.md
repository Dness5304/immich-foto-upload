# Fotos vom Handy aufs NAS mit Immich

Unsere Handys laden Fotos und Videos automatisch aufs eigene NAS. Dafür nutze ich Immich in Docker.

Stand: 24.12.2026, läuft bei mir. Hier liegen nur meine Ergänzungen. Die Hauptdatei kommt immer aktuell von Immich selbst.

## Einrichten

1. Nach der [Anleitung von Immich](https://docs.immich.app/install/docker-compose) `docker-compose.yml` und `.env` herunterladen.
2. Für die Grafikbeschleunigung auch `hwaccel.transcoding.yml` und `hwaccel.ml.yml` aus derselben Version in den Ordner legen.
3. In der `.env` den Speicherort und ein eigenes Datenbank-Passwort eintragen.
4. [docker-compose.override.yml](docker-compose.override.yml) daneben legen und die Pfade anpassen. Docker liest die Datei automatisch mit.
5. `docker compose up -d` starten und im Browser das erste Konto anlegen.
6. Die Immich-App auf dem Handy installieren, anmelden und dort die Sicherung einschalten.

## Was meine Ergänzung macht

- Videos werden mit der eingebauten Intel-Grafik umgerechnet (Quick Sync).
- Die Bilderkennung nutzt OpenVINO.
- Ein vorhandener Fotoordner wird nur lesend eingebunden. In Immich legst du ihn danach als externe Bibliothek an.
- Die Datenbank ist auf Festplatte statt SSD eingestellt.

## Wichtig

- Immich ist kein Backup. Die Fotos liegen damit erst einmal nur auf dem NAS, du brauchst eine zweite Kopie.
- Die Datenbank gehört mit in die Sicherung.
- Die `.env` enthält dein Passwort und gehört nicht auf GitHub.
- Vor Updates die Versionshinweise von Immich lesen.

Fragen und Verbesserungen gern als Issue.