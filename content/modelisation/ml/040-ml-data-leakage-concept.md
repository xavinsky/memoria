---
title: Fuite de données (data leakage)
subgroup: Data Preparation
---

**Définition** — information du test set (ou du futur) qui fuite dans l'entraînement, faussant l'évaluation à la hausse.

![Fuite et séparation correcte](../../diagrams/ml-data-leakage.svg)

**Exemple** : la moyenne apprise sur toutes les données contient déjà celle du test. Le score mesuré est alors meilleur
que celui qu'on obtiendra sur des données nouvelles.

:::compare
- **Doublons** : partagés entre train et test
- **Scaler / encoder** : fit sur tout le dataset avant le split
- **Oversampling** : appliqué avant le split
- **Feature dérivée de la target** : ex: une colonne prix_euros ≈ target convertie dans une autre unité
- **Information du futur** : agrégat calculé sur toute la période, valeur connue seulement après l'instant de prédiction (cf. [Cross-Validation](#ml-cross-validation-concept), `TimeSeriesSplit`)
- **Fuite de groupe** : un même client ou patient présent dans train et test (cf. [Cross-Validation](#ml-cross-validation-concept), `GroupKFold`)
:::

> [!TIP]
> **Règle générale** : toute transformation (scaler, encoder, imputer...) doit être fit uniquement sur le train set, puis appliquée (transform) identiquement au train et au test (cf. [Train/test split](#syn-ml-holdout), page Syntaxes).
