# 1. Default

## Projektkonfiguration für FastText

Vgl. Projekt `TIBKAT_LinSearch_Mapping_de_FT_default` in `annif_scripts/projects.cfg`

## Ablaufskript

Vgl. `annif_scripts/TIBKAT_LinSearch_Mapping_de_FT_default.sh`

## Evaluierung

Vgl. `results/eval_results/TIBKAT_LinSearch_Mapping_de_FT_default.txt`

Evaluation nach Klassen basierend auf `results/subject_results/TIBKAT_LinSearch_Mapping_de/TIBKAT_LinSearch_Mapping_de_FT_default.txt`:

![Fachabhängiger F1-Score](https://user-images.githubusercontent.com/16335927/108220260-d6273b00-7136-11eb-84da-ad31f5ae114f.png)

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