1. Neue CSV-/TSV-Datei mit folgenden Inhalten* erstellen, vorher ggf. prüfen, ob die Links noch aktuell sind. Hierzu siehe: http://uri.gbv.de/terminology/bk/ und http://api.dante.gbv.de/konzept_methoden/#liste_aller_untergeordneten_konzepte.

|   |   |
|---|---|
|   | http://uri.gbv.de/terminology/bk/ |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/5 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/0 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/1-2 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/3-4 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/7-8 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/6 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/9 | |
| http://api.dante.gbv.de/descendants?uri=http://uri.gbv.de/terminology/bk/10 | |

*die Notationen sind nicht alle besetzt  

2. Neues OpenRefine-Projekt mit dieser Tabelle erstellen
3. In OpenRefine den Reiter Rückgängig/Wiederholen öffnen, Button 'anwenden' aufrufen und die Schritte der Datei _bk.grel_ dort reinpasten und abarbeiten lassen (Warnung) Memory für OpenRefine vorher höhersetzen (Warnung). 
4. Tripel exportieren, z.B. als CSV, und in eine .ttl-Datei, die bereits folgenden Inhalt enthält, pasten. (Warnung) Tripel werden ggf. als Text in Anführungszeichen gesetzt, das müsste noch wegkorrigiert werden → Protege hilft beim Parsen auf die Sprünge

```
@prefix : <http://uri.gbv.de/terminology/bk/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@base <http://uri.gbv.de/terminology/bk/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
 
<http://uri.gbv.de/terminology/bk/> rdf:type owl:Ontology ; owl:imports skos: .
 
#### ab hier pasten

```

5. Mit Protege laden
6. URIs und Label raussparqln

```
prefix skos: <http://www.w3.org/2004/02/skos/core#>
 
select ?s (STR(?lab) AS ?label)
where {
?s a skos:Concept .
?s skos:inScheme <http://uri.gbv.de/terminology/bk/> .
?s skos:prefLabel ?lab .
}
order by ?s

```
7. Bei Bedarf Ergebnisse copypasten und als tsv speichern.

Autorin: Susanne Arndt