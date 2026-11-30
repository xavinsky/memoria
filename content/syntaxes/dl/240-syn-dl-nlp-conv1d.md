---
title: Conv1D — convolution pour du texte
subgroup: LLM
subsubgroup: NLP
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Convolution 1D après un Embedding
Keras: model.add(layers.**Conv1D**(filters=20, kernel_size=3))
PyTorch:
```
conv = nn.**Conv1d**(embedding_dim, 20, kernel_size=3)
# attend (batch, canaux, longueur)
sortie = conv(emb.transpose(1, 2))
```
Résultat: glisse uniquement le long de l'axe des mots (jamais sur l'axe de l'embedding) ; kernel_size = nb de mots consécutifs considérés — cf. page Modélisation ▸ [CNN pour du texte — Conv1D](#dl-nlp-conv1d)
