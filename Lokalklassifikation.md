Lokalklassifikationen oder -systematiken liegen in der Regel nicht in einer SKOS-Formalisierung vor. Da annif dies allerdings vorsieht, beschreiben wir hier zwei Lösungsansätze, eine Lokalklassifikation (oder sonstige unstrukturierte Klassifikationen) für annif aufzubereiten.

# Ansatz 1: Erstellung einer TSV-Datei
Die Beispiellokalklassifikation für Mathematik an der TIB ist auf der [Homepage der TIB](https://www.tib.eu/systematik/systemstelle.php?st_id=18) einsehbar und liegt glücklicherweise auch als EXCEL-Datei `Mathe-Lokalsystematik__Stand 201910.xlsx` vor. Mit OpenRefine bereiten wir die Tabelle auf. Hierzu sollten beim Import nach OpenRefine folgende Parameter gesetzt werden:
![image]()
Die Daten der Excel-Tabelle werden dann gemäß `TIBLokSysMath.grel` aufbereitet. Da annif URIs erwartet, erstellen wir diese ebenfalls durch diesen Schritt. Diese sind dann aber natürlich nicht dereferenzierbar.  Zum Schluss exportieren wir das Ergebnis als TSV-Datei `TIBLokSysMath.tsv` - damit wäre sie in annif verwendbar. 

![image](https://user-images.githubusercontent.com/16335927/100464188-71c38500-30cd-11eb-9bbb-cd599b68c7bb.png)

Diese Quick-and-Dirty-Methode hat zwei Nachteile:
* Weitere semantische Informationen, wie z. B. Verweise gehen hier verloren, denn annif erwartet in der TSV-Datei maximal die zwei Spalten, die hier erstellt werden. Hat die Klassifikation mehr zu verbieten, geht es hier leider verloren. Um das zu vermeiden, empfehlen wir [Ansatz 2 (siehe unten)](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/Lokalklassifikation#ansatz-2-skosifizieren-der-klassifikation).
* Spätestens ab Maui funktionieren diese URIs nicht, weil Maui URLs zum "Nachschlagen" im Netz erwartet.

# Ansatz 2: Skosifizieren der Klassifikation
Wieder gehen wir von der Beispiellokalklassifikation für Mathematik an der TIB aus, die als EXCEL-Datei vorliegt.
Um die Lokalklassifikation als SKOS zu modellieren, gehen wir sehr ähnlich wie oben vor, schieben jedoch ein oder zwei Schritte dazwischen, entfernen einige Spalten erst etwas später und packen noch ein paar Arbeitsschritte obendrauf. Dadurch können wir dann auch hierarchische Beziehungen der einzelnen Klassen abbilden.
Beim Import nach OpenRefine haben wir diesmal diese Importparameter verwendet:
![image](https://raw.githubusercontent.com/runnwerth/annif_automated_indexing_at_tib/main/vocab/TIBLokSysMath/eingangsparameter-open-refine.png)
Quelle (für bessere Lesbarkeit): [https://raw.githubusercontent.com/runnwerth/annif_automated_indexing_at_tib/main/vocab/TIBLokSysMath/eingangsparameter-open-refine.png](https://raw.githubusercontent.com/runnwerth/annif_automated_indexing_at_tib/main/vocab/TIBLokSysMath/eingangsparameter-open-refine.png)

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
Am Ende abspeichern. Die Datei sollte wie unser Beispiel `TIBLokSysMathForSKOS.ttl` aussehen und sich problemlos durch z.B. Protege laden lassen. In einem Git-Repository ließe sich die Datei dann auch veröffentlichen und über einen owl:import bei der Erstellung anderer semantischer Daten nachnutzen. In unserem Fall findet sich die Lokalklassifikation unter folgendem Link: https://raw.githubusercontent.com/runnwerth/annif_automated_indexing_at_tib/main/vocab/TIBLokSysMath/TIBLokSysMathForSKOS.ttl


Mitautorin: Susanne Arndt