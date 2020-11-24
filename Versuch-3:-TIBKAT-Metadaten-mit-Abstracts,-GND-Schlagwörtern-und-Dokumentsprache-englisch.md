# Kollektion
* TIBKAT-Metadaten mit Abstract, GND-Schlagwörtern und Dokumentsprache englisch
* 51.038 Metadatensätze

# Format 
FTX

# Lernverfahren
entsprechender Teil in `projects.cfg`

[TIBKAT_abstracts_GND_en_OP]

name=[TIBKAT_abstracts_GND_en_OP]

language=en

backend=omikuji

analyzer=snowball(english)

vocab=GND_vocab-pref-var


# Skript
`TIBKAT_abstracts_GND_en.sh`

# annif-Evaluation

| | |
|------------------------------|-----------------------|
|Precision (doc avg): |           0.12931034482758622|
|Recall (doc avg):   |            0.9827586206896551|
|F1 score (doc avg):  |           0.22570532915360506|
|Precision (subj avg): |          0.00034406527928724243|
|Recall (subj avg):     |         0.0003891407494294919|
|F1 score (subj avg):    |        0.00035748666431858605|
|Precision (weighted subj avg):|  0.8769999999999999|
|Recall (weighted subj avg):|     1.0|
|F1 score (weighted subj avg):|   0.9146507936507936|
|Precision (microavg):|           0.12931034482758622|
|Recall (microavg):    |          1.0|
|F1 score (microavg):   |         0.22900763358778625|
|F1@5:                   |        0.40147783251231534|
|NDCG:                    |       0.9934834219511803|
|NDCG@5:                   |      0.9934834219511803|
|NDCG@10:                   |     0.9934834219511803|
|Precision@1:                |    0.9655172413793104|
|Precision@3:                 |   0.43103448275862066|
|Precision@5:                  |  0.25862068965517243|
|LRAP:                          | 0.99066091954023|
|True positives:   |              150|
|False positives:   |             1010|
|False negatives:    |            0|
|Documents evaluated: |           116|

Evaluation nach Schlagwörtern siehe `subject_results/TIBKAT_abstracts_GND_en_OmikujiOP.txt`
