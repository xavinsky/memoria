---
title: Sortie d'une couche RNN — return_sequences & stacking
subgroup: Modèles de base
subsubgroup: RNN
---

Par défaut, une couche RNN ne renvoie que l'état interne du **dernier** pas de temps ($y = h_n$) — un seul vecteur par séquence, quelle que soit sa longueur.

![Les deux sorties](../../diagrams/dl-rnn-return-sequences.svg)

Avec 8 séquences de 10 pas, 3 variables et une couche de 32 unités : la sortie a la forme `(8, 32)` par défaut, et
`(8, 10, 32)` avec `return_sequences=True`.

> [!WARNING]
> Ce vecteur de sortie n'est **pas** directement la prédiction — c'est un résumé de taille $n_h$, passé ensuite à une couche Dense pour produire la vraie prédiction.

:::compare
- **return_sequences=False (défaut)** : une seule sortie par séquence (le dernier état) — adapté pour prédire **une** valeur future
- **return_sequences=True** : une sortie à **chaque** pas de temps — nécessaire pour prédire une séquence complète, **ou** pour empiler une autre couche RNN par-dessus
:::

> [!TIP]
> Pour empiler plusieurs couches RNN, **toutes** sauf la **dernière** doivent avoir `return_sequences=True` — sinon la couche suivante ne reçoit qu'un seul vecteur au lieu d'une séquence à traiter.
