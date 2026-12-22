# KI-Sprachassistent

Eine kleine Web-App aus einer einzelnen `index.html`, ohne Build-Tools oder API-Schlüssel im Browser. Sie nimmt gesprochene oder eingetippte Befehle entgegen, liest Antworten vor und öffnet passende Google-Maps-Suchen oder Routen.

## Bedienung

- **Sprechen:** startet die deutsche Spracheingabe, sofern der Browser sie unterstützt.
- **Befehl eingeben:** funktioniert auch ohne Browser-Spracherkennung.
- Unterstützte Muster: „Suche nach …“, „Zeige mir …“, „Navigiere/Fahre/Route zu …“ und „Öffne Google Maps“.
- Das Farbschema folgt automatisch der Hell-/Dunkelmodus-Einstellung des Geräts.

## Browser und Mikrofon

- **Chrome:** verwendet die Web-Speech-Schnittstelle, sofern sie in der installierten Version verfügbar ist. Mikrofonzugriff, Internetverbindung und eine sichere Seite (HTTPS oder `localhost`) sind erforderlich.
- **Firefox:** unterstützt die von dieser Seite verwendete Spracherkennung nicht. Die Texteingabe funktioniert weiterhin.
- Edge kann Spracheingabe ebenfalls bereitstellen; die Verfügbarkeit hängt von Browser-Version und Umgebung ab.

## Lokal starten

Im Projektordner einen lokalen Webserver starten:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Dann `http://localhost:8000/` im Browser öffnen und den Mikrofonzugriff erlauben. Mit `Ctrl+C` wird der Server beendet.

## Tests

Suche, Navigation, leere Eingabe und unbekannte Befehle wurden im integrierten Chromium-Browser geprüft. Die Spracheingabe mit einem echten Chrome-Browser und Mikrofon wurde hier nicht end-to-end getestet.
