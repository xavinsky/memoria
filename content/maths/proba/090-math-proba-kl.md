---
title: "La divergence KL est positive"
notations: true
---

Définition : [Entropie et KL](#proba-entropie-kl). On somme sur les $x$ où $P(x) > 0$, et on suppose $Q(x) > 0$ en ces
points.

::::derivation {start=1}

:::step Une inégalité sur le logarithme

Pour tout $u > 0$, la courbe $\ln u$ reste sous sa tangente en 1 :

```math
\ln u \leq u - 1
```

avec égalité seulement pour $u = 1$.
:::

:::step L'appliquer à chaque terme

```math
-D_{KL}(P \parallel Q) = \sum_x P(x) \ln \frac{Q(x)}{P(x)} \leq \sum_x P(x) \Big(\frac{Q(x)}{P(x)} - 1\Big)
```
:::

:::step Simplifier

```math
\sum_x Q(x) - \sum_x P(x) \leq 1 - 1 = 0
```

Donc $D_{KL}(P \parallel Q) \geq 0$, et elle n'est nulle que si $Q(x) = P(x)$ partout.
:::

::::

Conséquence : la cross-entropy $H(P, Q) = H(P) + D_{KL}$ est minimale quand le modèle $Q$ égale la réalité $P$.
