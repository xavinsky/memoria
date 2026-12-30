---
title: "Ensembles : variance d'une moyenne, gradient boosting"
notations: true
---

Modèle : [Méthodes d'ensemble](#ml-ensemble-methods).

## Pourquoi moyenner réduit la variance

$B$ modèles donnent des prédictions de même variance $s^2$, corrélées deux à deux avec un coefficient $\rho$. La
variance de leur moyenne est :

```math
Var\Big(\frac1B \sum_{b=1}^B h_b\Big) = \frac{1}{B^2}\big(B s^2 + B(B-1)\,\rho s^2\big) = \rho s^2 + \frac{1-\rho}{B}\, s^2
```

Le second terme disparaît quand $B$ grandit ; le premier reste. Pour gagner encore, il faut **réduire $\rho$** : c'est
le rôle du tirage de variables de la Random Forest.

## La part de points hors d'un tirage

Un point échappe à un tirage avec probabilité $1 - 1/n$, et à $n$ tirages avec :

```math
\Big(1 - \frac1n\Big)^n \;\xrightarrow[n \to \infty]{}\; e^{-1} \approx 0{,}368
```

## Gradient boosting : une descente de gradient sur les prédictions

On traite la prédiction $F(x_i)$ de chaque point comme une inconnue. Avec la perte $L = \tfrac12 (y_i - F(x_i))^2$ :

```math
-\frac{\partial L}{\partial F(x_i)} = y_i - F(x_i) = r_i
```

**Le résidu est l'opposé du gradient.** Ajouter $\eta\, h_m$, où $h_m$ imite les résidus, c'est un pas de
[descente de gradient](#ml-gradient-descent). Pour une autre perte, l'arbre apprend l'opposé de son gradient.
