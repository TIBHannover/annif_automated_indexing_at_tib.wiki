1. Download des aktuellen Dumps der Sachschlagwörter vom LDS der DNB: https://data.dnb.de/opendata/authorities-sachbegriff_lds_20200622.ttl.gz bzw. https://data.dnb.de/opendata/

2. Mit Protege Vorzugsbenennungen extrahieren:

```
select ?s ?prefName
where
{
?s a <https://d-nb.info/standards/elementset/gnd#SubjectHeadingSensoStricto> ;
<https://d-nb.info/standards/elementset/gnd#preferredNameForTheSubjectHeading> ?prefName .
}
```
3. TSV mit Ergebnissen anlegen


Autorin: Susanne Arndt