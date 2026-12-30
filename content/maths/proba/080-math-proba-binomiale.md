---
title: "Binomiale : espérance et variance"
notations: true
---

$X$ compte les succès de $n$ essais indépendants de probabilité $p$. Loi : [Lois discrètes](#proba-lois-discretes).

::::derivation {start=1}

:::step Écrire X comme une somme

$X = X_1 + \dots + X_n$, où $X_i$ vaut 1 si l'essai $i$ réussit, 0 sinon.
:::

:::step Un essai

```math
E[X_i] = 1 \times p + 0 \times (1-p) = p
\qquad
Var(X_i) = E[X_i^2] - p^2 = p - p^2 = p(1-p)
```
:::

:::step Additionner

L'espérance d'une somme est toujours la somme des espérances. Les variances s'ajoutent parce que les essais sont
indépendants.

```math
E[X] = np
\qquad
Var(X) = np(1-p)
```
:::

::::
