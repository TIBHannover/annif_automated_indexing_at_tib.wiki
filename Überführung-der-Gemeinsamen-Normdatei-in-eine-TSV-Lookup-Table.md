# Variante 1

1. Download des aktuellen Dumps der Sachschlagwörter vom LDS der DNB: https://data.dnb.de/opendata/authorities-sachbegriff_lds_20200622.ttl.gz bzw. https://data.dnb.de/opendata/

2. Extrahieren und mit Protege öffnen. Vorzugsbenennungen mit dem SPARQL-Plug-In snap abfragen. Hierzu einfach den folgenden Query kopieren und in Protege ausführen:

```
select ?s ?prefName
where
{
?s a <https://d-nb.info/standards/elementset/gnd#SubjectHeadingSensoStricto> ;
<https://d-nb.info/standards/elementset/gnd#preferredNameForTheSubjectHeading> ?prefName .
}
```
> Achtung! Die Verarbeitung der GND mit Protege erfordert ausreichend Arbeitsspeicher. Um Protege mehr Arbeitsspeicher zuzuweisen, kann man sich an folgenden Links orientieren: [Protege-Wiki](https://protegewiki.stanford.edu/wiki/Setting_Heap_Size)

3. Ergebnisse in Protege markieren, alles Kopieren und in eine vorbereitete TSV-Datei pasten, das Trennzeichen zwischen Spalte 1 und Spalte 2 ggf. noch durch einen korrekten Tabulator ersetzen und abspeichern.

# Variante 2

1. Download des aktuellen Dumps der Sachschlagwörter vom LDS der DNB: https://data.dnb.de/opendata/authorities-sachbegriff_lds_20200622.ttl.gz bzw. https://data.dnb.de/opendata/
Autorin: Susanne Arndt