Hier werden wir beschreiben, wie man GND-Sachschlagwörter skosifizieren kann.

1. Herunterladen des aktuellen Linked-Data-Dumps der GND-Sachschlagwörter von https://data.dnb.de/opendata/ (stabiler Link direkt zum Download einer Turtle-Serialisierung: https://data.dnb.de/opendata/authorities-sachbegriff_lds.ttl.gz)
2. [Jupyter-Notebook]() öffnen
3. Pfadangabe zum Turtle-Dump der GND-Sachschlagwörter an der angegebenen Stelle im Jupyter-Notebook ergänzen
4. Query ggf. anpassen --> Der Query ist aktuell so gestaltet, dass folgende Informationen übernommen werden: 
   * Identifier des Sachschlagwortes 
   * Vorzugsbenennung des Sachschlagwortes (gndo:preferredNameForTheSubjectHeading)
   * assoziative Relationen (gndo:relatedTerm, gndo:relatedSubjectHeading)
   * hierarchische Relationen (gndo:broaderTermGeneral, gndo:broaderTermGeneric, gndo:broaderTermInstantial, gndo:broaderTermPartitive)
   
   Durch den Query wird:
   * das Sachschlagwort als skos:Concept klassifiziert
   * die Vorzugsbenennung übernommen und mit der Property skos:prefLabel dem korrekten Sachschlagwort zugeordnet
   * die assoziierten Relationen übernommen