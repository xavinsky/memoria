---
title: Métriques de régression
subgroup: Métriques
notations: true
---

Mesurent l'écart entre prédiction et réalité pour une target continue — calculées après `.fit()`, pour **évaluer** le modèle (cf. [Choisir sa métrique](#ml-choose-metric), pour le critère de choix).

**Mean Squared Error (MSE)** — moyenne des erreurs au carré : pénalise fortement les grosses erreurs, mais pas dans l'unité de la target (unité²) ; très sensible aux outliers.

```math
MSE = \dfrac{1}{n}\sum_{i=1}^n (y_i-\hat y_i)^2
```

**Root Mean Squared Error (RMSE)** — racine du MSE : ramène l'erreur dans l'unité de la target, donc plus interprétable ; garde la forte pénalisation des grosses erreurs du MSE.

```math
RMSE = \sqrt{MSE}
```

**Mean Absolute Error (MAE)** — moyenne des erreurs absolues : pénalise chaque erreur proportionnellement à sa taille (contrairement au MSE) ; moins sensible aux outliers que MSE/RMSE.

```math
MAE = \dfrac{1}{n}\sum_{i=1}^n |y_i-\hat y_i|
```

**Max Error** — la plus grosse erreur commise par le modèle : utile pour borner l'erreur maximale tolérable (ex: équipement qui surchauffe au-delà d'un seuil).

```math
ME = \max_i |y_i-\hat y_i|
```

**Coefficient de détermination R²** — proportion de la variance de y expliquée par le modèle : sans unité (généralement ∈ [0,1]), donc comparable entre datasets différents ; métrique `.score()` par défaut d'un régresseur Sklearn (cf. [Choisir son modèle](#ml-model-selection)).

```math
R^2 = 1 - \dfrac{\sum_i (y_i-\hat y_i)^2}{\sum_i (y_i-\bar y)^2}
```

### Exemple

Quatre valeurs réelles 3, 5, 7, 9 (moyenne 6), prédites 2, 5, 8, 12. Les erreurs $y - \hat y$ valent 1, 0, −1, −3.

| Métrique | Calcul | Valeur |
|---|---|---|
| MSE | $(1 + 0 + 1 + 9) / 4$ | 2,75 |
| RMSE | $\sqrt{2{,}75}$ | 1,66 |
| MAE | $(1 + 0 + 1 + 3) / 4$ | 1,25 |
| Max Error | | 3 |
| R² | $1 - 11 / 20$ | 0,45 |

![Les quatre erreurs](../../diagrams/ml-erreurs-regression.svg)

Pourquoi R² compare le modèle à la moyenne : [démonstration](#math-regression-ols-theorie-r2).

> [!TIP]
> Implémentation Sklearn de chacune (cf. page Syntaxes ▸ [Métriques de régression](#syn-ml-metrics-regression)).
