---
title: "K-means : pourquoi il converge"
notations: true
---

```math
J = \sum_{j=1}^{K}\sum_{x_i \in C_j} \lVert x_i - \mu_j \rVert^2
```

$J$ est l'inertie. Modèle : [K-means](#ml-kmeans).

::::derivation {start=1}

:::step Affecter ne peut pas augmenter J

À centres fixés, chaque point contribue par sa distance à son centre. Le mettre au centre le plus proche minimise cette
contribution.
:::

:::step La moyenne est le meilleur centre

À groupes fixés, on dérive par rapport à $\mu_j$ et on annule :

```math
\frac{\partial J}{\partial \mu_j} = -2 \sum_{x_i \in C_j} (x_i - \mu_j) = 0
\qquad\Longrightarrow\qquad
\mu_j = \frac{1}{\lvert C_j \rvert} \sum_{x_i \in C_j} x_i
```
:::

:::step L'algorithme s'arrête

$J$ ne monte jamais, et il n'y a qu'un nombre fini de façons de répartir les points. L'algorithme finit donc sur une
répartition stable.
:::

::::

Stable ne veut pas dire meilleure possible : un autre départ peut donner un $J$ plus petit.
