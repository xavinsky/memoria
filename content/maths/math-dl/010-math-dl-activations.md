---
title: "Activations : dérivées et gradient qui s'éteint"
notations: true
---

Modèle : [Fonctions d'activation](#dl-activation).

## Les dérivées

| $f(z)$ | $f'(z)$ | Maximum de $f'$ |
|---|---|---|
| sigmoïde $\sigma(z)$ | $\sigma(z)(1 - \sigma(z))$ | 0,25 |
| $\tanh(z)$ | $1 - \tanh^2(z)$ | 1, en 0 seulement |
| ReLU | 1 si $z > 0$, sinon 0 | 1 |

La dérivée de la sigmoïde est démontrée dans [Sigmoïde](#math-regression-sigmoide).

![Les trois dérivées](../../diagrams/math-activations-derivees.svg)

## Pourquoi le gradient s'éteint

Dans un réseau à une unité par couche, $a_l = f(w_l a_{l-1} + b_l)$. La règle de la chaîne donne, de la sortie à la
couche 1 :

```math
\frac{\partial a_L}{\partial a_1} = \prod_{l=2}^{L} f'(z_l)\, w_l
```

Avec la sigmoïde, chaque facteur $f'$ vaut au plus 0,25 : sauf poids supérieurs à 4, le produit décroît au moins comme
$(0{,}25\,\lvert w\rvert)^{L-1}$. Avec des facteurs supérieurs à 1, il **explose** au contraire.

Les remèdes : ReLU et ses variantes, une bonne initialisation des poids, la
[normalisation](#dl-normalization-layers) et les connexions résiduelles.
