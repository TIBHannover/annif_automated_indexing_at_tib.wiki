Lokalklassifikationen oder -systematiken liegen in der Regel nicht in einer SKOS-Formalisierung vor. Da annif dies allerdings vorsieht, beschreiben wir hier zwei Lösungsansätze, eine Lokalklassifikation (oder sonstige unstrukturierte Klassifikationen) für annif aufzubereiten.

# Ansatz 1: Erstellung von Fake URIs
Die Beispiellokalklassifikation für Mathematik an der TIB ist auf der [Homepage der TIB](https://www.tib.eu/systematik/systemstelle.php?st_id=18) einsehbar und liegt glücklicherweise auch als EXCEL-Datei `Mathe-Lokalsystematik__Stand 201910.xlsx` vor. Mit OpenRefine bereiten wir die Tabelle gemäß `TIBLokSysMath.grel` auf und speichern sie als TSV-Datei `TIBLokSysMath.tsv` für annif. 

![image](https://user-images.githubusercontent.com/16335927/100464188-71c38500-30cd-11eb-9bbb-cd599b68c7bb.png)

Diese Quick-and-Dirty-Methode hat zwei Nachteile:
* Weitere semantische Informationen, wie z. B. Verweise gehen verloren.
* Spätestens ab Maui funktionieren die Fake-URIs nicht, weil Maui die URIs "nachschlägt".

# Ansatz 2: Skosifizieren der Klassifikation
Wieder gehen wir von der Beispiellokalklassifikation für Mathematik an der TIB aus, die als EXCEL-Datei vorliegt.
Um die Lokalklassifikation als SKOS zu modellieren, gehen wir sehr ähnlich wie oben vor, schieben jedoch ein oder zwei Schritte dazwischen, entfernen einige Spalten erst etwas später und packen noch ein paar Arbeitsschritte obendrauf.
Den neuen Ablauf aller Arbeitsschritte haben wir in der Datei `TIBLokSysMathForSKOS.grel` angelegt.
Das Ergebnis in OpenRefine exportieren wir als tsv-Datei und müssen diese dann noch ein bisschen aufhübschen:
* Löschen der ersten Zeile
* Ersetzen einiger Zeichen (z.B. mit Notepad++ unter Verwendung des Suchmodus "erweitert")
   * `\t` durch `\n` ersetzen
   * `"<` durch `<` ersetzen
   * `@de ."` durch `@de .` ersetzen
   * `""` durch `"` ersetzen
* Zeile hinzufügen (z.B. in Zeile 1), die das Prefix für `skos:` definiert: `@prefix skos: <http://www.w3.org/2004/02/skos/core#> .`
* Unter den Präfix-Definitionen ggf. noch folgendes ergänzen:
   ```
   @base <http://uricorn.fly/tib_lok_sy> .
   @prefix math: <http://uricorn.fly/tib_lok_sy#> .
   
   math: a owl:Ontology ; owl:imports skos: . 
   ```
Am Ende abspeichern. Die Datei sollte wie unser Beispiel `TIBLokSysMathForSKOS.ttl` aussehen.


Mitautorin: Susanne Arndt