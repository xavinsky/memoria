---
title: "Rétropropagation : les équations"
notations: true
---

Un réseau de $L$ couches : $a_0 = x$, puis $z_l = W_l\, a_{l-1} + b_l$ et $a_l = f(z_l)$. La perte $J$ dépend de $a_L$.
On pose $\delta_l = \partial J / \partial z_l$, « l'erreur » de la couche $l$. Modèle :
[Forward & Backward](#dl-backpropagation).

::::derivation {start=1}

:::step La dernière couche

```math
\delta_L = \nabla_{a_L} J \odot f'(z_L)
```

$\odot$ multiplie élément par élément.
:::

:::step D'une couche à la précédente

$J$ ne dépend de $z_l$ qu'à travers $z_{l+1} = W_{l+1} f(z_l) + b_{l+1}$. La règle de la chaîne donne :

```math
\delta_l = \big(W_{l+1}^\top\, \delta_{l+1}\big) \odot f'(z_l)
```
:::

:::step Les gradients des poids

Comme $z_l = W_l a_{l-1} + b_l$ :

```math
\frac{\partial J}{\partial W_l} = \delta_l\, a_{l-1}^\top
\qquad\qquad
\frac{\partial J}{\partial b_l} = \delta_l
```
:::

::::

Chaque $\delta_l$ se calcule à partir de $\delta_{l+1}$ : une seule passe de la sortie vers l'entrée donne tous les
gradients.

### Le raccourci de la sortie

Avec une sigmoïde et la Log Loss, ou un softmax et la cross-entropy, la dérivée de l'activation se simplifie avec celle
de la perte : $\delta_L = \hat y - y$ ([softmax](#math-ml-softmax),
[Log Loss](#math-regression-log-loss-derivation)).
