# Projektkonfiguration für Omikuji Bonsai

Vgl. Projekt `TIBKAT_LinSearch_de_OB` in `projects.cfg`

```
[TIBKAT_LinSearch_de_OB]
name=TIBKAT_LinSearch_de_OB
language=de
backend=omikuji
analyzer=snowball(german)
vocab=LinSearch
cluster_balanced=False
cluster_k=100
max_depth=3
```

# Ablaufskript

Vgl. `TIBKAT_LinSearch_de_OB.sh`

# Evaluierung


||
|-|
Precision (doc avg):            0.13209008017607296
Recall (doc avg):               0.9898731855578263
F1 score (doc avg):             0.22870842802850347
Precision (subj avg):           0.15864674210530083
Recall (subj avg):              0.9653905572919314
F1 score (subj avg):            0.25695701628070927
Precision (weighted subj avg):  0.21532978675492503
Recall (weighted subj avg):     0.9998363801335733
F1 score (weighted subj avg):   0.33893562840356795
Precision (microavg):           0.13209008017607293
Recall (microavg):              0.9998363801335733
F1 score (microavg):            0.23335167476987856
F1@5:                           0.4051417460816532
NDCG:                           0.9977507437339729
NDCG@5:                         0.9977130442455123
NDCG@10:                        0.9977507437339729
Precision@1:                    0.9845346643609495
Precision@3:                    0.43803385211968765
Precision@5:                    0.26414871875491275
LRAP:                           0.9959297274224772
True positives:                 67218
False positives:                441662
False negatives:                11
Documents evaluated:            50888

F1-Score einzelner Fächer basierend auf `subject_results/TIBKAT_LinSearch_de_OB.txt`

![LinSearch_OB](https://user-images.githubusercontent.com/16335927/107236250-cff1da00-6a25-11eb-9b4a-a6858d7d51af.png)