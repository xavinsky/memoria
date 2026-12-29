---
title: Régression logistique — MLE et log-vraisemblance
notations: true
---

```math
L(\beta) = \prod_{i=1}^n \hat p_i^{\,y_i}(1-\hat p_i)^{1-y_i}
```

La probabilité prédite est $\hat p_i = \sigma(x_i \beta)$, où $\sigma$ est la [sigmoïde](#math-regression-sigmoide).

**Vraisemblance (likelihood)** d'un modèle de Bernoulli ($y_i\in\{0,1\}$ : classe réelle, $\hat p_i$ : probabilité prédite) — produit des probabilités de Bernoulli de chaque observation. Contrairement à l'OLS (minimiser une somme de carrés), la régression logistique n'a pas de solution fermée : les coefficients sont estimés en maximisant cette vraisemblance (MLE, cf. [Théorème de Bayes](#proba-bayes-naive-bayes)), par une méthode itérative.

```math
\log L(\beta) = \sum_{i=1}^n \Big(y_i\log \hat p_i + (1-y_i)\log(1-\hat p_i)\Big)
```

**Log-vraisemblance** (ce qu'on maximise en pratique) — maximiser le log plutôt que le produit direct transforme un produit de petits nombres (instable numériquement) en somme, sans changer l'argmax.

> [!TIP]
> La version à minimiser de cette expression (son opposé) est la **log-loss**, utilisée comme fonction de coût pour entraîner un classifieur en ML (cf. [Log Loss](#ml-log-loss), onglet Modélisation).

**z au lieu de t** — les tests sur les coefficients reposent sur la normalité **asymptotique** de l'estimateur du maximum de vraisemblance (test de Wald) → loi normale, pas de degrés de liberté à choisir. Ce résultat est une approximation, d'autant meilleure que n est grand.

> [!TIP]
> **Conditions d'inférence allégées vs OLS** : pas besoin de résidus normaux ni de variance constante (homoscédasticité) comme pour OLS — la lecture des p-values et IC des coefficients reste la même. Restent nécessaires : des observations **indépendantes**, une relation **linéaire dans le logit**, et pas de **séparation parfaite** des classes (les coefficients du MLE partent alors à l'infini).
