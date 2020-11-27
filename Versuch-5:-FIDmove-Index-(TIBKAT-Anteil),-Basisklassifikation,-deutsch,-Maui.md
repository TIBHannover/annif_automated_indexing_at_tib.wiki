Die Daten wurden testweise bereitgestellt.

# Kollektion
* FID-Move-TIBKAT-Metadaten mit Basisklassifikation und Dokumentsprache deutsch
* 33.867 Metadatensätze

# Format 
FTX

# Lernverfahren
Maui, entsprechender Teil in `projects.cfg`

```
[FIDmove_BK_de_maui]
name=FIDmove_BK_de_maui
language=de
backend=maui
endpoint=http://mauiserver:8080/mauiserver/
tagger=FIDmove_BK_de_maui
vocab=bk
limit=1000
```

# Skript
`FIDmove_BK_de_maui.sh`

# annif-Evaluation

| | |
|------------------------------|-----------------------|
|Precision (doc avg):|            0.6076112412177986|
|Recall (doc avg):    |           0.6586065573770491|
|F1 score (doc avg):   |          0.5950772360608426|
|Precision (subj avg):  |         0.00014029447618556392|
|Recall (subj avg):      |        0.00015611788696512355|
|F1 score (subj avg):     |       0.00014570774555248912|
|Precision (weighted subj avg):|  0.5919608047897521|
|Recall (weighted subj avg):|     0.6447368421052632|
|F1 score (weighted subj avg):|   0.6115271524714248|
|Precision (microavg):|           0.5526315789473685|
|Recall (microavg):    |          0.6447368421052632|
|F1 score (microavg):   |         0.5951417004048583|
|F1@5:                   |        0.5986599011189175|
|NDCG:                    |       0.7060590961404182|
|NDCG@5:                   |      0.7060590961404182|
|NDCG@10:                   |     0.7060590961404182|
|Precision@1:                |    0.8278688524590164|
|Precision@3:                 |   0.6448087431693988|
|Precision@5:                  |  0.6117486338797814|
|LRAP:                |           0.6641001952051133|
|True positives:       |          147|
|False positives:       |         119|
|False negatives:        |        81|
|Documents evaluated:     |       122|

Evaluation nach Schlagwörtern siehe `subject_results/FIDmove_GND_de_maui.txt`
