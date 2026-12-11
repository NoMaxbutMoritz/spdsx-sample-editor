# SPD-SX Sample-Editor

Ein Sample-Editor und Routing-Planer für das Sampling-Pad **SPD-SX** – eine einzelne HTML-Datei, läuft komplett im Browser.

## Funktionen

- **Kits** anlegen, duplizieren, umbenennen, Tempo setzen
- **Pads** wie am Gerät (3×3) plus externe Trigger (Trig 1/2 Head/Rim) und Fußschalter
- Pro Pad ein **Main- und Sub-Sample** mit Level, Pan und Ausgang, dazu Tonhöhe, Loop, Mono, Mute-Gruppe
- **Routing-Matrix** pro Kit: Samples × Ausgänge (MASTER, SUB, PHONES – umbenennbar und erweiterbar), inkl. Metronom-Klick und „alle auf …“
- **Samples** per Drag & Drop laden (WAV), vorhören, auf Pads ziehen; Tasten 1–9 spielen die Pads
- Rückgängig/Wiederholen, Pad kopieren/einfügen
- Projekt als **JSON** sichern und laden, **CSV-Einstellungsblatt** zum Übertragen aufs Gerät

## Benutzen

`index.html` im Browser öffnen. Das Projekt wird automatisch im Browser gespeichert (localStorage).

## Grenzen

- Der Editor liest und schreibt **keine Dateien des SPD-SX**. Das Kit-Format ist nicht dokumentiert; Einstellungen werden per Einstellungsblatt von Hand übertragen.
- Ob das Original-SPD-SX unterschiedliche Ausgänge für Main und Sub erlaubt oder nur pro Pad, ist nicht geprüft.
- Geladener Ton bleibt nur im offenen Tab; im Projekt stehen nur die Sample-Namen.
- Die Beispiel-Kits beim ersten Öffnen sind ausgedacht.

Kein Produkt von Roland.
