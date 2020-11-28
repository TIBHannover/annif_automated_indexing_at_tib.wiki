annif kann automatisch gegen einen optimal kuratierten Goldstandard evaluiert werden. Er repräsentiert hochwertige Erschließung. Die Entwickler von annif und die ZBW schlagen einen Anteil von 10- 15% der Grundmenge vor. Bei unseren Datenmengen ist das nicht realistisch, deswegen haben wir in der Regel etwa einen Umfang von 100 Dokumenten für den Goldstandard zusammengestellt.

Aus der Datenkollektion wird eine Teilmenge abgetrennt, welche die optimale Erschließung repräsentiert. Die jeweiligen Datensätze können aus den bereits konvertierten Daten herausgezogen werden.

Offen ist derzeit, wie groß der Goldstandard sein sollte, um eine möglichst gute Evaluierung zu ermöglichen.

Wir haben den Goldstandard in einem Spreadsheat gesammelt und dort bereits die ID, wie wir sie auch im Dateinamen verwenden extrahiert. Mit OpenRefine basteln wir aus den Katalogdaten die entsprechenden Dateinamen (vgl. `Goldstandard_TIBKATLokSysMath.grel`) Aus der daraus resultierenden CSV-Datei gleichen wir automatisch die jeweiligen Dateien ab.

# Skriptname
extract_goldstandard.sh

## Aufruf
* ggf. `chmod +x extract_goldstandard.sh`
* `./extract_goldstandard.sh`

# Technische Voraussetzung
* GNU/Linux: Konsole

# To Do
- [ ] Den Link und den Zielordner als Übergabeparameter angeben, anstatt sie in das Skript einzugeben.


Vorherige Seite: [4. Übersetzen der Daten in die annif-Syntax](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/%C3%9Cbersetzen-des-Dumps-in-die-annif-Syntax)

Nächste Seite: [6. Anlegen / Konfigureren eines annif-Projektes](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/Aufsetzen-eines-annif-Projektes)