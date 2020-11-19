Sebastian Peters hat für die (Linux-)Konsole ein Skript (TIB-GitLab-Konto notwendig) bereitgestellt, um OAI-Dumps herunterzuladen. Für unsere Zwecke mussten wir es ein bisschen modifizieren. Es ist [hier](https://git.tib.eu/peterss/oaic/-/blob/master/oaic) (in einem geschlossenen Bereich der TIB) angegeben.

Falls die Kollektion sehr groß ist, kann das Herunterladen sehr, sehr lange dauern (Stunden). Das Ausgabeformat sind 100 Datensätze im angegeben XML-Format pro Datei.

Falls der Download abbricht, kann man der Ausgabe die für den Dateinamen nötige Paketnummer und das _Resumption Token_ ablesen und für eine Fortsetzung eintragen.

# Skriptname
getdump.sh

## Aufruf
* ggf. `chmod +x getdump.sh`
* `./getdump.sh`

# Technische Voraussetzung
* GNU/Linux: Konsole
* [XMLStarlet](https://en.wikipedia.org/wiki/XMLStarlet)

# To Do
- [ ] Den Link wieder als Übergabeparameter angeben, anstatt ihn in das Skript einzugeben.

Vorherige Seite: [1. Definition des Daten-Dumps](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/1.-Definition-des-Daten-Dumps)

Nächste Seite: [3. Vorbereiten der Klassifikation oder des Vokabulars](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/3.-Vorbereiten-der-Klassifikation-oder-des-Vokabulars-f%C3%BCr-annif)