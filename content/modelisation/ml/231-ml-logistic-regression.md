---
title: Régression logistique
subgroup: Modèles
subsubgroup: Modèles linéaires
---

[[P:LogisticRegression]]

Malgré son nom, c'est un modèle de **classification** : il prédit la probabilité d'appartenir à une classe. Il part de
la même somme pondérée que la [régression linéaire](#ml-linear-regression), puis la passe dans la sigmoïde.

![La régression linéaire et la régression logistique côte à côte](../../diagrams/ml-linear-logistic.svg)

**Les graphes montrent des modèles à une variable** : avec deux variables, le seuil de décision devient une droite
dans le plan ; au-delà, un hyperplan.

La sigmoïde donne une probabilité ; au seuil de 0,5, elle tranche entre les deux classes. Les points entourés sont mal
classés.

```math
\hat p = \sigma(X\beta) = \dfrac{1}{1+e^{-X\beta}}
```

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $y$ | | la vraie classe : 0 ou 1 |
| $\hat p$ | p chapeau | la probabilité prédite d'être dans la classe 1 |
| $X\beta$ | | la somme pondérée des variables, la même qu'en [régression linéaire](#ml-linear-regression) |
| $\sigma$ | sigma | la sigmoïde, qui ramène tout nombre entre 0 et 1 |
| $e$ | | la constante d'Euler, environ 2,718 |

### Ce qui change par rapport à la régression linéaire

| | Régression linéaire | Régression logistique |
|---|---|---|
| Cible | un nombre | une classe (0 ou 1) |
| Sortie | $X\beta$, non bornée | $\sigma(X\beta)$, entre 0 et 1 |
| Erreur à réduire | [MSE](#ml-metrics-regression) : écarts au carré | [Log Loss](#ml-log-loss) : pénalise une probabilité sûre et fausse |
| Solution | exacte en un calcul, ou descente de gradient | toujours par itérations ([MLE](#math-regression-logit-theorie)), `lbfgs` par défaut |
| Lecture d'un coefficient | effet sur la valeur prédite | effet sur le log des cotes (*log-odds*) |
| Régularisation par défaut | aucune | L2 |

La boucle reste celle de la descente de gradient : prédire, mesurer l'erreur, corriger. Seules la prédiction et l'erreur
changent.

> [!WARNING]
> **Piège** : `LogisticRegression` est régularisée L2 **par défaut** (hyperparamètre `C`, cf.
> [Hyperparamètres](#ml-hyperparams-choice)) : un `LogisticRegression()` « nu » n'est pas un pur MLE, sauf à passer
> explicitement `penalty=None`.

:::compare
- **Avantages** : rapide à entraîner, coefficients interprétables, probabilités en sortie, bon baseline de classification
- **Limites** : suppose les log-odds linéaires en les features ; aucune non-linéarité sans feature engineering ; sensible aux outliers et à la multicolinéarité (cf. [VIF](#syn-regression-vif))
:::
