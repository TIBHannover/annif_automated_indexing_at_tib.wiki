# Projektkonfiguration für Omikuji Parabel

Vgl. Projekt `TIBKAT_LinSearch_de_OP` in `projects.cfg`

```
[TIBKAT_LinSearch_de_OP]
name=TIBKAT_LinSearch_de_OP
language=de
backend=omikuji
analyzer=snowball(german)
vocab=LinSearch
```

# Ablaufskript

Vgl. `TIBKAT_LinSearch_de_OP.sh`

# Evaluierung


||
|-|
Precision (doc avg):            0.13209008017607296
Recall (doc avg):               0.9898731855578263
F1 score (doc avg):             0.22870842802850347
Precision (subj avg):           0.15826715631003668
Recall (subj avg):              0.9653905572919314
F1 score (subj avg):            0.2564626659938388
Precision (weighted subj avg):  0.21478933398833328
Recall (weighted subj avg):     0.9998363801335733
F1 score (weighted subj avg):   0.33819752757166704
Precision (microavg):           0.13209008017607293
Recall (microavg):              0.9998363801335733
F1 score (microavg):            0.23335167476987856
F1@5:                           0.4051473606525878
NDCG:                           0.9977585809138314
NDCG@5:                         0.99772495801613
NDCG@10:                        0.9977585809138314
Precision@1:                    0.9845543153592202
Precision@3:                    0.43803385211968765
Precision@5:                    0.2641526489545669
LRAP:                           0.9959408317961034
True positives:                 67218
False positives:                441662
False negatives:                11
Documents evaluated:            50888

F1-Score einzelner Fächer basierend auf `subject_results/TIBKAT_LinSearch_de_OP.txt`

![LinSearch_OP](https://user-images.githubusercontent.com/16335927/107235539-0e3ac980-6a25-11eb-89d4-ec9d16a1811d.png)