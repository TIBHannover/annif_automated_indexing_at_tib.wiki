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

F1-Score einzelner Fächer basierend auf `subject_results/TIBKAT_LinSearch_de_FT.txt`

![LinSearch_TF](https://user-images.githubusercontent.com/16335927/107234856-66250080-6a24-11eb-8bff-c020e62d64a9.png)

# 2. Advanced Configuration: Limit=1000

## Projektkonfiguration für FastText

Vgl. Projekt `TIBKAT_LinSearch_de_FT_1` in `projects.cfg`

```
[TIBKAT_LinSearch_de_FT_1]
name=TIBKAT_LinSearch_de_FT_1
language=de
backend=fasttext
analyzer=snowball(german)
dim=1000
lr=0.25
epoch=5
loss=hs
limit=100
chunksize=24
vocab=LinSearch
```

## Ablaufskript

Vgl. `TIBKAT_LinSearch_de_FT_1.sh`

## Evaluierung

||
|-|
Precision (doc avg):            0.23433891858373074
Recall (doc avg):               0.9896039668815176
F1 score (doc avg):             0.3396979277294872
Precision (subj avg):           0.15524034458650932
Recall (subj avg):              0.9649005387466275
F1 score (subj avg):            0.26141374901179465
Precision (weighted subj avg):  0.19257352776672498
Recall (weighted subj avg):     0.9994496422674739
F1 score (weighted subj avg):   0.31631425809532215
Precision (microavg):           0.16790276472822502
Recall (microavg):              0.9994496422674739
F1 score (microavg):            0.2875059101907735
F1@5:                           0.4584425991221306
NDCG:                           0.9952018960285272
NDCG@5:                         0.9949180070272629
NDCG@10:                        0.9952018960285272
Precision@1:                    0.9803490017292879
Precision@3:                    0.4702483886181418
Precision@5:                    0.32351045433108006
LRAP:                           0.9930746706150685
True positives:                 67192
False positives:                332992
False negatives:                37
Documents evaluated:            50888


F1-Score einzelner Fächer basierend auf `subject_results/TIBKAT_LinSearch_de_FT_1.txt`

![LinSearch_TF_1](https://user-images.githubusercontent.com/16335927/107238012-a6d24900-6a27-11eb-8d3e-4298c4dff65e.png)