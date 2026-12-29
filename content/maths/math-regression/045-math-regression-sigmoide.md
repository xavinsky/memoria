---
title: Sigmoïde — définition et origine
notations: true
---

La sigmoïde ramène n'importe quel nombre $z$ entre 0 et 1 :

```math
\sigma(z) = \frac{1}{1 + e^{-z}}
```

| $z$ | très négatif | −4 | 0 | 4 | très positif |
|---|---|---|---|---|---|
| $\sigma(z)$ | proche de 0 | 0,018 | 0,5 | 0,982 | proche de 1 |

Dans la [régression logistique](#ml-logistic-regression), $z = X\beta$ et $\sigma(z)$ est la probabilité prédite.

### D'où elle vient

On veut une probabilité $p$, entre 0 et 1, alors que la somme pondérée $X\beta$ peut prendre n'importe quelle valeur.

::::derivation {start=1}

:::step Passer à la cote

La cote (*odds*) va de 0 à l'infini. Pour $p = 0{,}8$, elle vaut 4 : « 4 contre 1 ».

```math
\text{cote} = \frac{p}{1-p}
```
:::

:::step Prendre son logarithme

Le log des cotes (*log-odds*, ou *logit*) va de $-\infty$ à $+\infty$, comme $X\beta$. L'hypothèse du modèle est qu'ils
sont égaux :

```math
\log \frac{p}{1-p} = X\beta
```
:::

:::step Isoler la probabilité

```math
\frac{p}{1-p} = e^{X\beta}
\quad\Longrightarrow\quad
p\,(1 + e^{X\beta}) = e^{X\beta}
\quad\Longrightarrow\quad
p = \frac{e^{X\beta}}{1 + e^{X\beta}} = \frac{1}{1 + e^{-X\beta}} = \sigma(X\beta)
```

La sigmoïde est l'inverse du logit. $\qquad\blacksquare$
:::

::::

### Lire un coefficient

Augmenter $x_1$ de 1, les autres variables inchangées, ajoute $\beta_1$ au log des cotes : la cote est multipliée par
$e^{\beta_1}$. La probabilité, elle, ne varie pas d'une quantité fixe.

### Sa dérivée

Elle sert au calcul du gradient :

```math
\sigma'(z) = \frac{e^{-z}}{(1 + e^{-z})^2} = \frac{1}{1 + e^{-z}} \cdot \frac{e^{-z}}{1 + e^{-z}} = \sigma(z)\,\big(1 - \sigma(z)\big)
```

La pente est la plus forte en $z = 0$, où elle vaut 0,25, et presque nulle aux extrémités.
