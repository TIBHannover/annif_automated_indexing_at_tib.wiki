Hier werden wir beschreiben, wie man GND-Sachschlagwörter skosifizieren kann.

1. Herunterladen des aktuellen Linked-Data-Dumps der GND-Sachschlagwörter von https://data.dnb.de/opendata/ (stabiler Link direkt zum Download einer Turtle-Serialisierung: https://data.dnb.de/opendata/authorities-sachbegriff_lds.ttl.gz)
2. [Jupyter-Notebook](https://raw.githubusercontent.com/runnwerth/annif_automated_indexing_at_tib/main/vocab/GND/GND%20skosifizieren.ipynb) mit Anaconda Navigator oder Visual Studio Code öffnen.
3. Pfadangabe zum Turtle-Dump der GND-Sachschlagwörter an der angegebenen Stelle im Jupyter-Notebook ergänzen
4. Query ggf. anpassen --> Der Query ist aktuell so gestaltet, dass folgende Informationen übernommen werden: 
   * Identifier des Sachschlagwortes 
   * Vorzugsbenennung des Sachschlagwortes (gndo:preferredNameForTheSubjectHeading)
   * assoziative Relationen (gndo:relatedTerm, gndo:relatedSubjectHeading)
   * hierarchische Relationen (gndo:broaderTermGeneral, gndo:broaderTermGeneric, gndo:broaderTermInstantial, gndo:broaderTermPartitive)
   
   Durch den Query wird:
   * das Sachschlagwort als skos:Concept klassifiziert
   * die Vorzugsbenennung übernommen und mit der Property skos:prefLabel dem korrekten Sachschlagwort zugeordnet
   * die assoziierten Begriffe übernommen und mit der Property skos:related dem korrekten Schlagwort zugeordnet
   * die übergeordneten Begriffe übernommen und mit der Property skos:broader dem korrekten Schlagwort zugeordnet
5. Pfadangabe für die zu erstellende Datei an der im Jupyter-Notebook angegebenen Stelle ergänzen
6. Zelle ausführen
7. Erstellte Turtle-Datei öffnen und ggf. das durch rdflib erstellte Prefix für <http://www.w3.org/2004/02/skos/core#> durch skos: im gesamten Dokument ersetzen.