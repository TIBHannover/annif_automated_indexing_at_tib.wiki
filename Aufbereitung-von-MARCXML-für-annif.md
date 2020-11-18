Der Daten-Dump besteht aus Dateien, die jeweils 100 Dokumentdatensätze im MARCXML-Format enthalten. Um sie in die annif-Syntax zu übersetzen, müssen sie
* aufgespalten,
* in Textdateien mit den Metadaten und
* in Dateien mit den für annif vorgesehenen Erschließungsdaten geschrieben
werden. 

Bei besonders großen Datenmengen ist zu beachten, dass die normalen Kopier-, Verschiebe- oder Löschbefehle nicht mehr funktionieren. Dafür lohnen sich eigene kleine Routinen

**Beispiel**

`for f in *.xml ; do
     rm $f
done `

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

# Transformieren in eine txt-Datei ohne xml-Syntax
Die einzelnen XML-Dateien werden in TXT-Dateien umgewandelt. Dieser Teil des Korpus ist dann fertig für annif. Es fehlen allerdings noch die entsprechenden Erschließungsdaten, die annif lernen bzw. zuordnen soll.
Das Entfernen der XML-Syntax wird vornehmlich der Lesbarkeit (für den Menschen) vorgenommen. In einem Vortest haben wir keine großen Unterschiede zwischen den Metadaten mit und ohne XML-Syntax festgestellt.

## Skript
createTXTfromMARCXML.sh.sh

### Aufruf
* ggf. `chmod +x createTXTfromMARCXML.sh.sh`
* `./createTXTfromMARCXML.sh.sh`

## Technische Voraussetzungen
* GNU/Linux: Konsole

## To Do
* Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
* Pfadanpassung bzw. Parameterübergabe.
* Fortschrittsanzeige.
* Bessere Aufbereitung der Daten, indem für annif irrelevante Formalerschließungselemente entfernt werden (z. B. Seitenzahl).