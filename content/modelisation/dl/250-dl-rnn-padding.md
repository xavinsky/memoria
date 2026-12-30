---
title: Séquences de longueurs différentes — padding & masking
subgroup: Modèles de base
subsubgroup: RNN
---

[[P:Masking]]

Un tensor Keras impose que toutes les séquences d'un même batch aient la **même** longueur — or des séquences réelles ont souvent des longueurs différentes (ex: historiques de villes commençant à des dates différentes).

1. **Padding** : compléter les séquences courtes avec une valeur factice, absente des données réelles (ex: -1000), jusqu'à la longueur de la plus longue séquence — avec Masking, sa position ne change pas le résultat ; `padding='post'` (à la fin) est nécessaire à la version GPU (cuDNN) du LSTM / GRU. Sans Masking, préférer `'pre'` (défaut de `pad_sequences`) : les vraies valeurs arrivent en dernier dans l'état interne
2. **Masking** : ajouter une couche `Masking(mask_value=...)` en tout début de modèle, pour que la couche RNN ignore ces pas de temps factices pendant le forward/backward pass

**Exemple** avec la valeur factice −1000 :

```
[3, 5]          →  [3, 5, -1000, -1000]     masque  [1, 1, 0, 0]
[2, 7, 1, 4]    →  [2, 7,    1,     4]      masque  [1, 1, 1, 1]
```

Aux pas masqués, l'état caché est simplement recopié.

> [!WARNING]
> Ne **jamais** padder avec une valeur qui existe réellement dans les données (ex: 0 si le dataset contient de vrais zéros) — le modèle ne pourrait plus distinguer un vrai 0 d'un pas de temps factice à ignorer.
