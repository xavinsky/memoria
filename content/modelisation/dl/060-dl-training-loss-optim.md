---
title: Entraînement — loss & optimizer
subgroup: Fondamentaux
notations: true
---

Entraîner un réseau, c'est chercher les poids $\theta$ qui rendent la **perte** la plus petite. La méthode est la
[descente de gradient](#ml-gradient-descent), par petits lots de données.

### La boucle

1. Tirer un **lot** (*batch*) de `batch_size` exemples.
2. **Aller** : calculer les prédictions $\hat y = f_\theta(x)$.
3. Mesurer la **perte** $L(\hat y, y)$.
4. **Retour** : calculer le gradient $\nabla_\theta L$ par [rétropropagation](#dl-backpropagation).
5. **Mettre à jour** : $\theta \leftarrow \theta - \eta\, \nabla_\theta L$, ou une variante ([optimiseurs](#dl-optimizer-choice)).
6. Recommencer. Un passage sur toutes les données est une **époque**.

Avec 10 000 exemples et des lots de 32, une époque fait 313 mises à jour.

![La boucle](../../diagrams/dl-training-loop.svg)

### Les deux réglages de `model.compile`

| Tâche | Sortie | Perte |
|---|---|---|
| Régression | linéaire | `mse` : $\frac1n\sum (y - \hat y)^2$ |
| Classification binaire | sigmoïde | `binary_crossentropy` ([Log Loss](#ml-log-loss)) : $-\big(y\log\hat p + (1-y)\log(1-\hat p)\big)$ |
| Multiclasse | softmax | `categorical_crossentropy` : $-\log \hat p_{\text{vraie classe}}$ |

L'**optimizer** décide comment les poids bougent à partir du gradient ; `adam` est le point de départ.

> [!TIP]
> **Approximation universelle** : une seule couche cachée assez large peut approcher toute fonction continue. Le théorème
> ne dit ni quelle largeur, ni comment trouver les poids ; en pratique, la profondeur est plus efficace.
