---
title: Décomposition biais / variance
notations: true
---

Les données suivent $y = f(x) + \epsilon$, avec un bruit de moyenne 0 et de variance $\sigma^2$. Le modèle
$\hat f$ dépend du jeu d'entraînement tiré au hasard : $E[\cdot]$ est la moyenne sur ces tirages et sur le bruit, au point
$x$. Modèle : [Biais / variance](#ml-bias-variance).

::::derivation {start=1}

:::step Isoler le bruit

```math
E\big[(y - \hat f)^2\big] = E\big[(f - \hat f + \epsilon)^2\big] = E\big[(f - \hat f)^2\big] + \sigma^2
```

Le terme croisé $2\,E[\epsilon\,(f - \hat f)]$ est nul : le bruit nouveau est indépendant du modèle et de moyenne 0.
:::

:::step Ajouter et retrancher la prédiction moyenne

```math
f - \hat f = \big(f - E[\hat f]\big) + \big(E[\hat f] - \hat f\big)
```
:::

:::step Développer le carré

Le premier morceau est un nombre fixe, le second a une moyenne nulle : le terme croisé disparaît.

```math
E\big[(f - \hat f)^2\big] = \big(f - E[\hat f]\big)^2 + E\big[(\hat f - E[\hat f])^2\big]
```
:::

:::step Nommer les termes

```math
E\big[(y - \hat f)^2\big] = \underbrace{\big(f - E[\hat f]\big)^2}_{\text{biais}^2} + \underbrace{Var(\hat f)}_{\text{variance}} + \sigma^2
```
:::

::::

![Le compromis](../../diagrams/math-biais-variance.svg)

Un modèle trop simple se trompe en moyenne (biais). Un modèle trop souple change beaucoup d'un jeu à l'autre (variance).
