---
title: "Ridge et Lasso : solutions"
notations: true
---

On minimise la somme des carrés des écarts, augmentée d'une pénalité. La constante est mise de côté : variables et
cible sont centrées. Modèles : [Régularisation](#ml-regularization).

## Ridge : une solution exacte

```math
J(\beta) = \lVert y - X\beta \rVert^2 + \alpha \lVert \beta \rVert^2
```

::::derivation {start=1}

:::step Calculer le gradient

Le premier terme se dérive comme pour la [régression linéaire](#math-regression-ols-theorie-fermee), le second donne
$2\alpha\beta$ :

```math
\nabla J(\beta) = -2X^\top (y - X\beta) + 2\alpha\beta
```
:::

:::step L'annuler

```math
(X^\top X + \alpha I)\,\hat\beta = X^\top y
\qquad\Longrightarrow\qquad
\hat\beta = (X^\top X + \alpha I)^{-1} X^\top y
```
:::

:::step Pourquoi l'inverse existe toujours

Pour tout vecteur $v \neq 0$ et $\alpha > 0$ :

```math
v^\top (X^\top X + \alpha I)\, v = \lVert Xv \rVert^2 + \alpha \lVert v \rVert^2 > 0
```

La matrice est donc inversible, **même avec des variables colinéaires**, et la solution est le minimum unique.
:::

::::

$I$ est la matrice identité (des 1 sur la diagonale) : on ajoute $\alpha$ à la diagonale de $X^\top X$.

## Lasso : le seuillage, avec une variable

La valeur absolue n'est pas dérivable en 0 : il n'y a pas de formule générale. Avec une seule variable, on peut
résoudre à la main :

```math
J(\beta) = \sum_i (y_i - \beta x_i)^2 + \alpha \lvert\beta\rvert
```

::::derivation {start=1}

:::step Chercher une solution positive

Pour $\beta > 0$, la dérivée est $-2\sum x_i y_i + 2\beta \sum x_i^2 + \alpha$. Elle s'annule en

```math
\beta = \frac{\sum x_i y_i - \alpha/2}{\sum x_i^2}
```

valable seulement si $\sum x_i y_i > \alpha/2$.
:::

:::step Chercher une solution négative

De même, $\beta = (\sum x_i y_i + \alpha/2) / \sum x_i^2$, valable si $\sum x_i y_i < -\alpha/2$.
:::

:::step Sinon, le minimum est en 0

Si $\lvert\sum x_i y_i\rvert \leq \alpha/2$, la pente est négative à gauche de 0 et positive à droite : le minimum est
exactement en $\beta = 0$.
:::

::::

Avec plusieurs variables, la **descente par coordonnées** applique ce seuillage à un coefficient à la fois, les autres
fixés, et recommence jusqu'à stabilité : c'est l'algorithme de `Lasso` dans scikit-learn.
