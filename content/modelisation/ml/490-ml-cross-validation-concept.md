---
title: Validation croisée (cross-validation)
subgroup: Test
notations: true
---

Répète le split train/test K fois sur des sous-échantillons différents, puis moyenne les K scores obtenus — réduit la dépendance au hasard d'un split unique (Holdout Method), qui peut donner un score optimiste ou pessimiste selon le tirage.

![Cinq plis](../../diagrams/ml-cross-validation.svg)

1. Couper les données d'entraînement en $K$ plis.
2. Pour chaque pli : entraîner sur les $K - 1$ autres, noter sur celui-ci.
3. Faire la moyenne des $K$ scores, et regarder leur dispersion.

```math
\bar s = \frac1K \sum_{k=1}^{K} s_k
```

Ici $\bar s = 0{,}82$, avec un écart-type de 0,03 : entre deux modèles, un écart de 0,01 ne veut rien dire.

**Le splitter par défaut n'est pas toujours un K-Fold classique** : `cross_validate(model, X, y, cv=5)` choisit automatiquement KFold (régression) ou StratifiedKFold (classification, préserve les proportions de classes dans chaque fold) — mais d'autres splitters existent pour des données qui ne sont **pas** i.i.d., utilisés notamment dans les pipelines Sklearn en passant un objet splitter plutôt qu'un entier à `cv=`.

:::compare
- **KFold — régression, données i.i.d.** : K folds découpés sans tenir compte d'une structure particulière des données
- **StratifiedKFold — classification** : préserve la proportion de chaque classe dans chaque fold — choisi automatiquement par cv=entier sur un classifieur
- **TimeSeriesSplit — Time Series** : chaque fold d'entraînement précède chronologiquement son fold de test, jamais de shuffle (cf. [Time Series](#ml-ts-decomposition))
- **GroupKFold — données groupées** : garde chaque groupe (ex: patient, utilisateur) entier dans un seul fold — évite qu'un même groupe fuite entre train et test
:::

> [!WARNING]
> **Ce que la cross-validation ne fait pas** : elle n'entraîne pas un modèle utilisable, elle ne fait qu'**estimer** la performance attendue. Une fois validé, il faut réentraîner sur l'ensemble des données (cf. [Workflow ML](#ml-lifecycle)).

> [!WARNING]
> **Score optimiste après réglage** : le meilleur score de CV obtenu en choisissant les hyperparamètres ne mesure plus la performance sur des données neuves. L'annoncer sur un test set resté à l'écart, ou par **validation croisée imbriquée** (la recherche d'hyperparamètres est refaite à l'intérieur de chaque fold externe : `cross_validate(GridSearchCV(...), X, y)`).

> [!TIP]
> **Choisir K** : compromis fiabilité / temps de calcul — règle empirique K=5 ou K=10.
