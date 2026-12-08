RIFFLOG WEB – Alpha 0.1 | The Nickajacks

START / VERÖFFENTLICHUNG
1. ZIP entpacken. Ordner RiffLog-Web vollständig behalten.
2. Für einen lokalen Test am Mac: Terminal öffnen, cd (mit Leerzeichen)
   eingeben, den Ordner ins Terminal ziehen und Enter drücken. Dann:
   python3 -m http.server 8000
   Im Browser http://localhost:8000 öffnen. Mit Ctrl+C Server beenden.
3. Für iPhones/Android: https://app.netlify.com/drop öffnen, kostenlosen
   Account verwenden und Ordner RiffLog-Web hineinziehen. Die erhaltene
   HTTPS-Adresse teilen. Kostenlose Hosting-Limits beachten. Die Website
   ist öffentlich erreichbar; keine persönlichen Daten oder Backups in
   den Hosting-Ordner kopieren. Für Updates dasselbe Projekt verwenden.
4. iPhone: Adresse in Safari öffnen, Teilen, Zum Home-Bildschirm.
   Android: im Browsermenü App installieren / Zum Startbildschirm.

FUNKTIONEN
Lokale Songbibliothek (Titel, BPM, Stimmung, Status, Notizen), Songstruktur
(Takte, Wiederholungen, Taktart, Reihenfolge), grafische Tabulaturen für
4/5-Saiter und Gitarre, individuelle Stimmungen, Audioaufnahme im
Vordergrund, Pegelanzeige, Zeitmarken, Probenmodus, Archiv, Wiedergabe,
Audioimport/-export, Songzuordnung, sechs konfigurierbare Schnellmarken,
JSON-Backup inklusive Audio und Import. Kein externer Dienst für Inhalte.
Manifest und Service Worker für Home-Screen/Offline-App-Shell.

GRENZEN / SICHERHEIT
Dies ist ein eigenständiger Web-Neuentwurf, kein Swift-Port. Kein
Cloud-Abgleich, keine Benutzerkonten, kein Audioschnitt, keine garantierte
Aufnahme im Hintergrund, kein erzwungenes WAV/Stereo. Audioformat hängt
vom Browser ab. Bildschirm eingeschaltet lassen. Lange Aufnahmen werden
bis zum Stoppen im Arbeitsspeicher gesammelt; nicht für wichtige lange
Proben verwenden, bevor Stabilität geprüft ist. Backup kann bei viel Audio
sehr groß werden; regelmäßig einzelne Dateien exportieren. Browserdaten
können gelöscht oder bei Speicherknappheit entfernt werden. Daten sind
an Browser und Webadresse gebunden; bei Adresswechsel Backup verwenden.
Beim Import werden gleiche IDs ersetzt; keine Konfliktauflösung.

TESTSTATUS
JavaScript-Syntax (node --check) geprüft. Automatisierter Browsertest
konnte nicht ausgeführt werden, da die Umgebung localhost blockiert.
Erst am Mac und dann auf iPhone/Android testen: Song anlegen, Riff
speichern, Seite neu laden, kurze Aufnahme mit Markierung, Archiv öffnen,
Audio abspielen/exportieren, Backup und Import prüfen, Offline-Start
prüfen. Keine Veröffentlichung durch ChatGPT vorgenommen.
