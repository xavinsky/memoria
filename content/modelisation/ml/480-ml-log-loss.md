---
title: Log loss — classification
subgroup: Entraînement (fit)
notations: true
---

```math
LogLoss = -\dfrac1n\sum_i y_i\log(\hat y_i) + (1-y_i)\log(1-\hat y_i)
```

![La perte selon la probabilité](../../diagrams/ml-logloss-curve.svg)

$y_i$ vaut 0 ou 1 et $\hat y_i$ est la probabilité prédite de la classe 1. Un seul des deux termes compte à chaque ligne.

| Vraie classe | $\hat y$ | Perte de la ligne |
|---|---|---|
| 1 | 0,9 | $-\ln 0{,}9 = 0{,}11$ |
| 1 | 0,5 | $-\ln 0{,}5 = 0{,}69$ |
| 0 | 0,95 | $-\ln 0{,}05 = 3{,}0$ |

```
SGDClassifier(loss='**log_loss**')
```

Loss de la régression logistique, dérivée de la maximisation du log-likelihood (cf. [Régression logistique — MLE](#math-regression-logit-theorie)) — pénalise infiniment une prédiction confiante et fausse ($\log(0) \to -\infty$).

```math
\nabla LogLoss = -\dfrac1n X^T(y-\hat y)
```

Même forme vectorielle que le gradient du MSE d'une régression linéaire (cf. [Gradient de l'OLS](#math-regression-ols-theorie-fermee), à un facteur 2 près) — seul $\hat y$ change : sigmoïde($X\beta$) en classification vs $X\beta$ en régression.

> [!TIP]
> Chaque famille de classifieur (Logit, SVC, Naive Bayes...) a sa propre Loss adaptée à son hypothèse h — `hinge` ≈ SVC, `log_loss` ≈ Logit.
