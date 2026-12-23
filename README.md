# KI-Sprachassistent

Eine kleine Web-App aus einer einzelnen `index.html`, ohne Build-Tools oder API-Schlüssel im Browser. Sie nimmt gesprochene oder eingetippte Befehle entgegen, liest Antworten vor und öffnet passende Google-Maps-Suchen, Routen oder Wetterseiten.

## Bedienung

- Beim Öffnen versucht die Seite automatisch, die Spracheingabe zu starten und auf **„Alexa“** zu warten. Erlaube den Mikrofonzugriff, wenn der Browser danach fragt.
- Sage „Alexa“, warte auf die Begrüßung und sprich danach deinen Befehl.
- Alexa wiederholt den erkannten Sprachbefehl und fragt nach Bestätigung. Erst „Ja“ führt ihn aus; „Nein“ fordert zur Wiederholung auf.
- **Alexa stoppen:** beendet das Zuhören. Manche Browser blockieren den automatischen Start; in diesem Fall einmal auf **„Alexa aktivieren“** tippen.
- Die Seite muss geöffnet bleiben; nach einer Maps-Navigation verlässt sie die App.
- **Befehl eingeben:** funktioniert auch ohne Browser-Spracherkennung.
- Unterstützte Muster: „Suche nach …“, „Zeige mir …“, „Navigiere/Fahre/Route zu …“ und „Öffne Google Maps“.
- Sage oder tippe **„Wie wird das Wetter heute?“** für deinen aktuellen Gerätestandort oder **„Wie wird das Wetter um 14 Uhr in Marienloh?“** für eine Stundenprognose an einem genannten Ort. Fragen wie **„Wird es um 14 Uhr in Marienloh regnen?“** werden mit Ja/Nein und Niederschlagswahrscheinlichkeit beantwortet. Beim aktuellen Standort ist Standortzugriff nötig. wetter.com wird nicht automatisch geöffnet; der Link erscheint nach der Ansage und kann bei Bedarf angeklickt werden.
- Das Farbschema folgt automatisch der Hell-/Dunkelmodus-Einstellung des Geräts.

Während Alexa aktiviert ist, bleibt die Spracherkennung eingeschaltet. Mikrofonzugriff und Internetverbindung sind nötig.

Für die Wettervorhersage werden die Standortkoordinaten an [Open-Meteo](https://open-meteo.com/) und [BigDataCloud](https://www.bigdatacloud.com/) gesendet. Open-Meteo liefert außerdem die Koordinaten zu einem gesprochenen Ortsnamen. BigDataCloud ermittelt den Ortsnamen für wetter.com, wenn der Gerätestandort verwendet wird.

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

Der automatische Seitenstart wurde in Google Chrome über `localhost` geprüft. Ein End-to-End-Test der Alexa-Erkennung mit echtem Mikrofon steht noch aus.
