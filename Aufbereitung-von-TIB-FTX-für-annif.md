FTX ist das TIB-eigene XML-Format, in welches sämtliche Daten für den TIB-Index konvertiert werden. Das Format hat gegenüber allen anderen Formaten den Vorteil, dass es am umfangreichsten ist: Die Erschließungsdaten sind mit ID und Benennung angegeben; Abstracts sind in den XML-Daten enthalten.

Der Daten-Dump besteht aus Dateien, die jeweils 100 Dokumentdatensätze enthalten. Um sie in die annif-Syntax zu übersetzen, müssen sie
* aufgespalten,
* in Textdateien mit den Metadaten und
* in Dateien mit den für annif vorgesehenen Erschließungsdaten geschrieben
werden.

Es ist empfehlenswert, die xml-, txt- und tsv-Dateien in verschiedenen Ordnern abzulegen.

Bei besonders großen Datenmengen ist zu beachten, dass die normalen Kopier-, Verschiebe- oder Löschbefehle nicht mehr funktionieren. Dafür lohnen sich eigene kleine Routinen

**Beispiel**

`for f in *.xml ; do
     rm $f
done `

# Aufsplitten des Dumps in eine xml-Datei pro Dokument
Zuerst werden die Dateien so aufgespalten, dass jede Datei einen Dokumentdatensatz im FTX-Format enthält. Um uns in unseren Daten besser zurecht zu finden nennen wir die Dateien in _<kollektion><identifier>.xml_, in diesem Beispiel _tibkat01232343542.xml_ um.

## Skript
split_dump_FTX.sh

### Aufruf
* ggf. `chmod +x split_dump_FTX.sh`
* `./split_dump_FTX.sh`

## Technische Voraussetzungen
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)
* xml-twig-tools

## To Do
- [ ] Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
- [ ] Pfadanpassung bzw. Parameterübergabe.
- [ ] Fortschrittsanzeige
- [ ] Speichermanagement

# Transformieren in eine txt-Datei ohne xml-Syntax
Die einzelnen XML-Dateien werden in TXT-Dateien umgewandelt. Dieser Teil des Korpus ist dann fertig für annif. Es fehlen allerdings noch die entsprechenden Erschließungsdaten, die annif lernen bzw. zuordnen soll.
Das Entfernen der XML-Syntax wird vornehmlich der Lesbarkeit (für den Menschen) wegen vorgenommen. In einem Vortest haben wir keine großen Unterschiede zwischen den Metadaten mit und ohne XML-Syntax festgestellt.

## Skript
createTXTfromFTX.sh

### Aufruf
* ggf. `chmod +x createTXTfromFTX.sh`
* `./createTXTfromFTX.sh`

### Technische Voraussetzungen
* GNU/Linux: Konsole

### To Do
- [ ] Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
- [ ] Pfadanpassung bzw. Parameterübergabe.
- [ ] Fortschrittsanzeige.
- [ ] Bessere Aufbereitung der Daten, indem für annif irrelevante Formalerschließungselemente entfernt werden (z. B. Seitenzahl).

# Erstellen der TSV-Dateien mit den Erschließungsdaten
Die Erschließungsdaten werden aus den XML-Dateien extrahiert.

## Basisklassifikation


### Skript
createTSVfromBKinFTX.sh

#### Aufruf
* ggf. `chmod +x createTSVfromBKinFTX.sh`
* `./createTSVfromBKinFTX.sh`

#### Technische Voraussetzungen
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)

#### To Do
- [ ] Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
- [ ] Pfadanpassung bzw. Parameterübergabe.
- [ ] Fortschrittsanzeige

## Gemeinsame Normdatei

### Skript
createTSVfromGNDinFTX.sh

#### Aufruf
* ggf. `chmod +x createTSVfromGNDinFTX.sh`
* `./createTSVfromGNDinFTX.sh`

#### Technische Voraussetzungen
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)

#### To Do
- [ ] Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
- [ ] Pfadanpassung bzw. Parameterübergabe.
- [ ] Fortschrittsanzeige

## Lokalsystematik der TIB für Mathematik

### Skript
createTSVfromLokSysMath.sh

#### Aufruf
* ggf. `chmod +x createTSVfromLokSysMath.sh`
* `./createTSVfromLokSysMath.sh`

#### Technische Voraussetzungen
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)

#### To Do
- [ ] Das Skript hat keine Abfangmöglichkeiten für fehlerhafte oder unvollständige Dateien.
- [ ] Pfadanpassung bzw. Parameterübergabe.
- [ ] Fortschrittsanzeige