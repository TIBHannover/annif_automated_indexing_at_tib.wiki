# Basiskonfiguration
## Projektkonfiguration für vw-multi

Vgl. Projekt `TIBKAT_LinSearch_de_vw-multi` in `projects.cfg`

```
[TIBKAT_LinSearch_de_vw-multi]
name=TIBKAT_LinSearch_de_vw-multi
language=de
backend=vw_multi
analyzer=snowball(german)
bit_precision=22
probabilities=1
limit=100
chunksize=2
vocab=LinSearch
```

# Ablaufskript

Vgl. `TIBKAT_LinSearch_de_vw-multi.sh`

## Evaluierung
||
|-|
Precision (doc avg):            0.1320547083791857
Recall (doc avg):               0.9897330084368285
F1 score (doc avg):             0.22865483701437164
Precision (subj avg):           0.12613682713556504
Recall (subj avg):              0.9640697532241151
F1 score (subj avg):            0.22167330154461573
Precision (weighted subj avg):  0.13827824990522536
Recall (weighted subj avg):     0.999568638533966
F1 score (weighted subj avg):   0.24185605813914024
Precision (microavg):           0.13205470837918568
Recall (microavg):              0.999568638533966
F1 score (microavg):            0.23328918659489783
F1@5:                           0.4046400061885048
NDCG:                           0.9926455295832579
NDCG@5:                         0.9923364667584799
NDCG@10:                        0.9926455295832579
Precision@1:                    0.9728226693916051
Precision@3:                    0.43622596027878213
Precision@5:                    0.26373997799088195
LRAP:                           0.9895816481822556
True positives:                 67200
False positives:                441680
False negatives:                29
Documents evaluated:            50888

Evaluation nach Klassen siehe `subject_results/TIBKAT_LinSearch_de_vw-multi.txt`

# Konfiguration mit etc (default)
## Projektkonfiguration für vw-multi

Vgl. Projekt `TIBKAT_LinSearch_de_vw-multi` in `projects.cfg`

```

```

# Ablaufskript

Vgl. `TIBKAT_LinSearch_de_vw-multi.sh`

## Evaluierung
||
|-|


Evaluation nach Klassen siehe `subject_results/TIBKAT_LinSearch_de_vw-multi_etc.txt`