# KI-Sprachassistent

Eine kleine Web-App aus einer einzelnen `index.html`, ohne Build-Tools oder API-Schlüssel im Browser. Sie nimmt gesprochene oder eingetippte Befehle entgegen, liest Antworten vor und öffnet passende Google-Maps-Suchen oder Routen.

## Bedienung

- **Frodo aktivieren:** startet das dauerhafte Zuhören, sofern der Browser es unterstützt. Sage „Frodo“, warte auf die Begrüßung und sprich danach deinen Befehl.
- **Frodo stoppen:** beendet das Zuhören. Die Seite muss geöffnet bleiben; nach einer Maps-Navigation verlässt sie die App.
- **Befehl eingeben:** funktioniert auch ohne Browser-Spracherkennung.
- Unterstützte Muster: „Suche nach …“, „Zeige mir …“, „Navigiere/Fahre/Route zu …“ und „Öffne Google Maps“.
- Das Farbschema folgt automatisch der Hell-/Dunkelmodus-Einstellung des Geräts.

Während Frodo aktiviert ist, bleibt die Spracherkennung eingeschaltet. Mikrofonzugriff und Internetverbindung sind nötig.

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

Wake-Word-Ablauf, Suche, Navigation, leere Eingabe und unbekannte Befehle wurden im integrierten Chromium-Browser mit simulierten Spracherkennungsergebnissen geprüft. Ein End-to-End-Test mit echtem Chrome-Mikrofon steht noch aus.
