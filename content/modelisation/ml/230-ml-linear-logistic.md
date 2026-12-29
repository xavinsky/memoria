---
title: Régression linéaire & logistique
subgroup: Modèles
subsubgroup: Modèles linéaires
---

[[P:LinearRegression]] · [[P:LogisticRegression]]

![Droite des moindres carrés et sigmoïde](../../diagrams/ml-linear-logistic.svg)

La droite est celle qui rend les écarts au carré les plus petits. La sigmoïde donne une probabilité ; au seuil de 0,5,
elle tranche entre les deux classes. Les points entourés sont mal classés.

![Deux façons de trouver la droite](../../diagrams/ml-gradient-descent.svg)

`LinearRegression` calcule directement le minimum. La descente de gradient (`SGDRegressor`, ou un neurone sans
activation) y va par corrections : la pente de la courbe des écarts indique dans quel sens corriger, et de combien.
Ici seule la pente de la droite varie.

![Les deux algorithmes](../../diagrams/ml-linear-algorithm.svg)

Les deux modèles les plus simples, et les premiers à essayer avant d'aller vers plus complexe — combinent tous deux linéairement les features ($X\beta$), mais diffèrent dans la façon de passer de cette combinaison à la prédiction.

```math
\text{LinearRegression : } \hat y = X\beta \qquad\qquad \text{LogisticRegression : } \hat y = \sigma(X\beta) = \dfrac{1}{1+e^{-X\beta}}
```

:::compare
- **LinearRegression — régression** : target continue, sortie non bornée ; solution **exacte** en une étape ($\hat\beta=(X^\top X)^{-1}X^\top y$, cf. [Régression linéaire (OLS) — solution mathématique](#math-regression-ols-theorie-fermee)), pas de descente de gradient nécessaire ; Loss = MSE
- **LogisticRegression — classification** : target binaire, sortie = probabilité bornée [0,1] via la sigmoïde ; **pas** de solution fermée, coefficients estimés par MLE de façon itérative (cf. [Régression logistique — MLE](#math-regression-logit-theorie)) ; Loss = Log Loss
:::

> [!WARNING]
> **Piège** : contrairement à LinearRegression (aucune régularisation par défaut), `LogisticRegression` est régularisée L2 **par défaut** (hyperparamètre `C`, cf. [Hyperparamètres](#ml-hyperparams-choice)) — un `LogisticRegression()` "nu" n'est donc pas un pur MLE, sauf à passer explicitement `penalty=None`.

:::compare
- **Avantages** : rapides à entraîner, coefficients directement interprétables (effet de chaque feature, toutes choses égales par ailleurs), bons baselines avant d'essayer un modèle plus complexe
- **Limites** : supposent une relation linéaire entre features et target (ou log-odds pour Logit) — aucune non-linéarité captée sans feature engineering manuel ; sensibles aux outliers et à la multicolinéarité (cf. [VIF](#syn-regression-vif))
:::

> [!TIP]
> Pour lire les résultats d'un modèle déjà entraîné (coefficients, p-values, R²/Pseudo R²...), cf. [Lire ses résultats](#ml-read-results), et Lire le résumé d'une régression / régression logistique, page Syntaxes.
