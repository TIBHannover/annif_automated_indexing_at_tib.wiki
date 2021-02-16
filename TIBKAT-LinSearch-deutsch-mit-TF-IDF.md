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


Evaluation nach Klassen basierend auf `subject_results/TIBKAT_LinSearch_Mapping_de_TFIDF.txt`:

![Fachabhängiger F1-Score]()