# 1. Basisparameter

## Projektkonfiguration für FastText

Vgl. Projekt `TIBKAT_LinSearch_de_FT` in `projects.cfg`

```
[TIBKAT_LinSearch_de_FT]
name=TIBKAT_LinSearch_de_FT
language=de
backend=fasttext
analyzer=snowball(german)
dim=100
lr=0.25
epoch=5
loss=hs
limit=100
chunksize=24
vocab=LinSearch
```

## Ablaufskript

Vgl. `TIBKAT_LinSearch_de_FT.sh`

## Evaluierung


||
|-|
Precision (doc avg):            0.18089433252733053
Recall (doc avg):               0.9896131373473772
F1 score (doc avg):             0.2846744595427978
Precision (subj avg):           0.1471837055155223
Recall (subj avg):              0.96498253860748
F1 score (subj avg):            0.2464147218368691
Precision (weighted subj avg):  0.18404238873213527
Recall (weighted subj avg):     0.9994347677341623
F1 score (weighted subj avg):   0.3004206893149436
Precision (microavg):           0.14933623155550518
Recall (microavg):              0.9994347677341623
F1 score (microavg):            0.2598460824503055
F1@5:                           0.4295416420249387
NDCG:                           0.9963603947956583
NDCG@5:                         0.9961910111277934
NDCG@10:                        0.9963603947956583
Precision@1:                    0.9823337525546297
Precision@3:                    0.4493430016244825
Precision@5:                    0.2894903186081853
LRAP:                           0.9947794703289082
True positives:                 67191
False positives:                382740
False negatives:                38
Documents evaluated:            50888

Evaluation nach Klassen siehe `subject_results/TIBKAT_LinSearch_de_FT.txt`