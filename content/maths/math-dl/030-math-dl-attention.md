---
title: "Attention : pourquoi diviser par la racine de d"
notations: true
---

Le score entre une query et une key est leur produit scalaire sur $d_k$ dimensions. Modèle :
[Self-Attention](#dl-transformer-attention).

```math
q \cdot k = \sum_{i=1}^{d_k} q_i\, k_i
```

Supposons les $q_i$ et $k_i$ indépendants, de moyenne 0 et de variance 1. Chaque produit $q_i k_i$ a alors pour moyenne 0
et pour variance 1, et les variances de termes indépendants s'ajoutent :

```math
E[q \cdot k] = 0
\qquad
Var(q \cdot k) = d_k
\qquad
Var\Big(\frac{q \cdot k}{\sqrt{d_k}}\Big) = 1
```

![Softmax saturé ou non](../../diagrams/math-attention-softmax.svg)

Sans la division, pour $d_k = 64$, les scores ont un écart-type de 8 : le softmax donne presque tout le poids à un seul
token. Sa dérivée, $p_j(\delta_{jl} - p_l)$, est alors presque nulle, et l'apprentissage s'arrête. $\delta_{jl}$ vaut 1
si $j = l$, 0 sinon.
