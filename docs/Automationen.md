# Automationen

Die Integration feuert bei neuen Dateien das Ereignis `foto_upload_new_files` mit diesen Feldern:

- `count`: Anzahl neuer Dateien seit der letzten Abfrage
- `total`: aktuelle Gesamtzahl
- `entry_id`: Kennung der Integration

Eine fertige Beispielautomation liegt unter `examples/new-upload-notification.yaml`. Zusätzlich gibt es Sensoren für Verbindung, Version, Dateien, Speicher, aktive und archivierte Alben, letzten Upload, Backup und abgelaufene Links. Neu angelegte Alben erscheinen automatisch ohne erneutes Einrichten der Integration.

## Fertige Blueprints

Unter `blueprints/automation/thoms263/` liegen drei importierbare Vorlagen:

- **Server nicht erreichbar** – meldet einen länger dauernden Verbindungsausfall.
- **Speicher wird knapp** – meldet das Unterschreiten eines frei wählbaren GiB-Grenzwerts.
- **Sicherung fehlerhaft** – meldet eine nicht gesunde automatische Sicherung.

Die gewünschte Benachrichtigungsaktion wird beim Erstellen der Automation im Home-Assistant-Editor ausgewählt. Dadurch funktionieren die Vorlagen mit der Home-Assistant-App, Telegram und anderen eingerichteten Benachrichtigungsdiensten, ohne einen bestimmten Dienst fest einzubauen.

Zum Importieren in Home Assistant unter **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren** eine dieser Adressen einfügen:

- `https://raw.githubusercontent.com/ThomS263/foto-upload-home-assistant/main/blueprints/automation/thoms263/foto_upload_server_offline.yaml`
- `https://raw.githubusercontent.com/ThomS263/foto-upload-home-assistant/main/blueprints/automation/thoms263/foto_upload_low_storage.yaml`
- `https://raw.githubusercontent.com/ThomS263/foto-upload-home-assistant/main/blueprints/automation/thoms263/foto_upload_backup_problem.yaml`
