Der Daten-Dump besteht aus Dateien, die jeweils 100 Dokumentdatensätze im MARCXML-Format enthalten. Um sie in die annif-Syntax zu übersetzen, müssen sie
* aufgespalten,
* in Textdateien mit den Metadaten und
* in Dateien mit den für annif vorgesehenen Erschließungsdaten geschrieben
werden. 

Bei besonders großen Datenmengen ist zu beachten, dass die normalen Kopier-, Verschiebe- oder Löschbefehle nicht mehr funktionieren. Dafür lohnen sich eigene kleine Routinen

**Beispiel**
`for f in *.xml ; do`

    `rm $f`

`done `

# Aufsplitten des Dumps in eine xml-Datei pro Dokument
Zuerst werden die Dateien so aufgespalten, dass jede Datei einen Dokumentdatensatz im MARCXML-Format enthält. Um uns in unseren Daten besser zurecht zu finden nennen wir die Dateien in _<kollektion><identifier>.xml_, in diesem Beispiel _tibkat01232343542.xml_ um.

## Skript
split_dump.sh

### Aufruf
* ggf. `chmod +x split_dump.sh`
* `./split_dump.sh`

## Technische Voraussetzungen
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)

## To Do
* Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
* Pfadanpassung bzw. Parameterübergabe.
* Fortschrittsanzeige

# 