---
title: "GAN : l'équilibre"
notations: true
---

$p_r$ est la densité des vraies données, $p_g$ celle des exemples fabriqués. Modèle : [GAN](#dl-gan).

```math
V(D, G) = \int \Big(p_r(x) \log D(x) + p_g(x) \log(1 - D(x))\Big)\, dx
```

::::derivation {start=1}

:::step Le meilleur discriminateur, à générateur fixé

On maximise point par point $a \log y + b \log(1-y)$. La dérivée $a/y - b/(1-y)$ s'annule en $y = a/(a+b)$ :

```math
D^*(x) = \frac{p_r(x)}{p_r(x) + p_g(x)}
```
:::

:::step Ce que le générateur minimise alors

En reportant $D^*$, on fait apparaître la divergence de **Jensen-Shannon**, une version symétrique de la
[divergence KL](#proba-entropie-kl) :

```math
V(D^*, G) = -\log 4 + 2\, JS(p_r \,\|\, p_g)
```
:::

:::step L'équilibre

$JS$ est positive et ne vaut 0 que si les deux lois sont égales. Au mieux, $p_g = p_r$ : le discriminateur répond alors
$D^* = 1/2$ partout, il ne sait plus distinguer.
:::

::::

![Le discriminateur optimal](../../diagrams/math-gan.svg)

Ce raisonnement suppose des réseaux sans limite et un $D$ optimal à chaque pas. En pratique, rien ne garantit que
l'entraînement atteigne cet équilibre.
