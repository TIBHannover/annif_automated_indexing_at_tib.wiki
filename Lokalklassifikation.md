Lokalklassifikationen oder -systematiken liegen in der Regel nicht in einer SKOS-Formalisierung vor. Da annif dies allerdings vorsieht, beschreiben wir hier zwei Lösungsansätze, eine Lokalklassifikation (oder sonstige unstrukturierte Klassifikationen) für annif aufzubereiten.

# Ansatz 1: Erstellung von Fake URIs
Die Beispiellokalklassifikation für Mathematik an der TIB ist auf der [Homepage der TIB](https://www.tib.eu/systematik/systemstelle.php?st_id=18) einsehbar und liegt glücklicherweise auch als EXCEL-Datei `Mathe-Lokalsystematik__Stand 201910.xlsx` vor. Mit OpenRefine bereiten wir die Tabelle gemäß `TIBLokSysMath.grel` auf und speichern sie als TSV-Datei `TIBLokSysMath.tsv` für annif. 

![image](https://user-images.githubusercontent.com/16335927/100464188-71c38500-30cd-11eb-9bbb-cd599b68c7bb.png)

Diese Quick-and-Dirty-Methode hat zwei Nachteile:
* Weitere semantische Informationen, wie z. B. Verweise gehen verloren.
* Spätestens ab Maui funktionieren die Fake-URIs nicht, weil Maui die URIs "nachschlägt".

# Ansatz 2: Skosifizieren der Klassifikation
Wieder gehen wir von der Beispiellokalklassifikation für Mathematik an der TIB aus, die als EXCEL-Datei vorliegt.
Um die Lokalklassifikation als SKOS zu modellieren, müssen wir hier jetzt eigentlich nur noch ein paar Schritte auf das draufsetzen, was wir eben schon erarbeitet haben.


Mitautorin: Susanne Arndt