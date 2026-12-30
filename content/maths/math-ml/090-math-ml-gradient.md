---
title: "Descente de gradient : pourquoi elle descend"
notations: true
---

Modèle : [Descente de gradient](#ml-gradient-descent).

## À l'opposé du gradient

Près de $\beta$, la perte ressemble à une droite (développement de Taylor) :

```math
L(\beta + h) \approx L(\beta) + \nabla L(\beta)^\top h
```

On choisit le déplacement $h = -\eta\, \nabla L(\beta)$ :

```math
L(\beta - \eta \nabla L) \approx L(\beta) - \eta\, \lVert \nabla L(\beta) \rVert^2 \leq L(\beta)
```

La perte baisse tant que le gradient n'est pas nul et que $\eta$ reste assez petit pour que l'approximation tienne.

## Jusqu'où peut aller le taux d'apprentissage

Sur la parabole $L(\beta) = \tfrac a2 (\beta - \beta^*)^2$, avec $a > 0$ :

::::derivation {start=1}

:::step Écrire un pas

```math
\beta^{(k+1)} = \beta^{(k)} - \eta\, a\, (\beta^{(k)} - \beta^*)
```
:::

:::step Suivre l'écart au minimum

```math
\beta^{(k+1)} - \beta^* = (1 - \eta a)\, (\beta^{(k)} - \beta^*)
```

donc $\beta^{(k)} - \beta^* = (1 - \eta a)^k\, (\beta^{(0)} - \beta^*)$.
:::

:::step Conclure

L'écart tend vers 0 si $\lvert 1 - \eta a \rvert < 1$, c'est-à-dire si $0 < \eta < 2/a$.
:::

::::

![Trois taux d’apprentissage](../../diagrams/math-gradient-taux.svg)

Plus la courbure $a$ est forte, plus le pas doit être petit. Avec des features d'échelles très différentes, la courbure
change d'une direction à l'autre : le pas est dicté par la pire, et les autres avancent lentement. C'est pourquoi on met
les features à la même échelle.
