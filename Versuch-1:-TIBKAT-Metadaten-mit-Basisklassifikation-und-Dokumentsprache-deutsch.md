# Kollektion
* TIBKAT-Metadaten mit Basisklassifikation und Dokumentsprache deutsch
* 936.599 Metadatensätze 

# Systematik / Vokabular
[Basisklassifikation](https://de.wikipedia.org/wiki/Basisklassifikation)

[Vgl. hier die Aufbereitung der Basisklassifikation für annif](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/%C3%9Cberf%C3%BChrung-der-Basisklassifikation-in-eine-TSV-Lookup-Table)

# Format 
MARCXML

[Vgl. hier die Aufbereitung von MARCXML für annif](https://github.com/runnwerth/annif_automated_indexing_at_tib/wiki/Aufbereitung-von-MARCXML-f%C3%BCr-annif)

# Lernverfahren
entsprechender Teil in `projects.cfg`:

[TIBKAT_BK_de_OP]

name=[TIBKAT_BK_de_OP

language=de

backend=omikuji

analyzer=snowball(german)

vocab=bk

# Skript
`TIBKAT_BK_de.sh`

# annif-Evaluation
|||
|------------------------------|-----------------------|
|Precision (doc avg): |           0.17222222222222225|
|Recall (doc avg):  |             1.0|
|F1 score (doc avg):     |        0.2834876763448192|
|Precision (subj avg):   |        0.08830339054742982|
|Recall (subj avg):    |          0.16316035530621786|
|F1 score (subj avg):  |          0.1076700116672066|
|Precision (weighted subj avg): | 0.5550325506546704|
|Recall (weighted subj avg): |    1.0|
|F1 score (weighted subj avg):  | 0.6747586642747933|
|Precision (microavg):|           0.17222222222222222|
|Recall (microavg):    |          1.0|
|F1 score (microavg):   |         0.2938388625592417|
|F1@5:                   |        0.4833868732678257|
|NDCG:                    |       0.9979724094025733|
|NDCG@5:                   |      0.9974205991664195|
|NDCG@10:                   |     0.9979724094025733|
|Precision@1:|                    0.996031746031746|
|Precision@3: |                   0.5462962962962963|
|Precision@5:  |                  0.3396825396825397|
|LRAP:          |                 0.9966931216931216|
|True positives: |                434|
|False positives: |               2086|
|False negatives:  |              0|
|Documents evaluated: |           252|

Evaluation nach Klassen siehe `subject_results/TIBKAT_BK_de_OP.txt`