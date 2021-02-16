# Projektkonfiguration für TF-IDF

Vgl. Projekt `TIBKAT_LinSearch_de_TFIDF` in `projects.cfg`

```
[TIBKAT_LinSearch_Mapping_de_TFIDF]
name=TIBKAT_LinSearch_de_Mapping_TFIDF
language=de
backend=tfidf
analyzer=snowball(german)
limit=100
vocab=LinSearch
```

# Ablaufskript

Vgl. `TIBKAT_LinSearch_Mapping_de_TFIDF.sh`

# Evaluierung


||
|-|
Precision (doc avg):            0.12155911020279832
Recall (doc avg):               0.9166525834512392
F1 score (doc avg):             0.21070601567378802
Precision (subj avg):           0.0019655776410817867
Recall (subj avg):              0.012053667430763637
F1 score (subj avg):            0.0030537537202411803
Precision (weighted subj avg):  0.20998135259301712
Recall (weighted subj avg):     0.9201237561171518
F1 score (weighted subj avg):   0.30664428100212515
Precision (microavg):           0.1215591102027983
Recall (microavg):              0.9201237561171518
F1 score (microavg):            0.2147475564519908
F1@5:                           0.33696914231814407
NDCG:                           0.7995221161223015
NDCG@5:                         0.7693730774725748
NDCG@10:                        0.7995221161223015
Precision@1:                    0.6929728030183934
Precision@3:                    0.3331695750144107
Precision@5:                    0.21870382015406384
LRAP:                           0.7460697301525769
True positives:                 61859
False positives:                447021
False negatives:                5370
Documents evaluated:            50888


Evaluation nach Klassen basierend auf `subject_results/TIBKAT_LinSearch_de_TFIDF.txt`:

![Fachabhängiger F1-Score](https://user-images.githubusercontent.com/16335927/107232195-6b348080-6a21-11eb-9f8d-ba3ab22d19e4.png)