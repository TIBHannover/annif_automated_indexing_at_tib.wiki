# Kollektion
* TIBKAT-Metadaten mit Abstract, GND-Schlagworten und Dokumentsprache deutsch
* 85.431 Metadatensätze

# Format 
FTX

# Lernverfahren
entsprechender Teil in `projects.cfg`:

[TIBKAT_abstract_GND_de_OP]

name=[TIBKAT_abstract_GND_de_OP]

language=de

backend=omikuji

analyzer=snowball(german)

vocab=GND_vocab-pref-var

# Skript
`TIBKAT_abstracts_GND_de.sh`

# annif-Evaluation

|||
|------------------------------|-----------------------|
|Precision (doc avg):     |       0.10952380952380954 |
|Recall (doc avg):       |        1.0 |
|F1 score (doc avg):     |        0.1962481962481962 |
|Precision (subj avg):    |       6.355241416279365e-05|
|Recall (subj avg):        |      6.355241416279365e-05|
|F1 score (subj avg):       |     6.355241416279365e-05|
|Precision (weighted subj avg):|  1.0|
|Recall (weighted subj avg): |    1.0|
|F1 score (weighted subj avg):|   1.0|
|Precision (microavg):      |     0.10952380952380952|
|Recall (microavg):          |    1.0|
|F1 score (microavg):         |   0.19742489270386265|
|F1@5:            |               0.35600907029478457|
|NDCG:             |              1.0|
|NDCG@5:            |             1.0|
|NDCG@10:            |            1.0|
|Precision@1:         |           1.0|
|Precision@3:          |          0.36507936507936506|
|Precision@5:           |         0.21904761904761905|
|LRAP:                   |        1.0|
|True positives:          |       23|
|False positives:          |      187|
|False negatives:           |     0|
|Documents evaluated:        |    21|

Evaluation nach Schlagwörtern siehe `subject_results/TIBKAT_abstracts_GND_de_OP.txt`