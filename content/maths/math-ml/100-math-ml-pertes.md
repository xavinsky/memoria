---
title: "MSE et MAE : moyenne et médiane"
notations: true
---

On cherche la constante $c$ qui minimise la perte sur $y_1, \dots, y_n$. Modèle :
[Loss de régression](#ml-loss-functions).

## MSE : la moyenne

```math
L(c) = \frac1n \sum_i (y_i - c)^2
\qquad
L'(c) = -\frac2n \sum_i (y_i - c)
```

La dérivée s'annule pour $\sum_i y_i = n\, c$, soit $c = \bar y$. $L''(c) = 2 > 0$ : c'est un minimum.

## MAE : la médiane

```math
L(c) = \frac1n \sum_i \lvert y_i - c \rvert
\qquad
L'(c) = \frac{n_{<} - n_{>}}{n}
```

$n_<$ compte les valeurs sous $c$, $n_>$ celles au-dessus (formule valable quand $c$ n'est égal à aucune valeur). La perte
baisse tant qu'il y a plus de valeurs au-dessus qu'en dessous, puis monte : le minimum est la **médiane**.

![Les deux pertes](../../diagrams/math-mse-mae.svg)

Déplacer la valeur 100 vers 1 000 change la moyenne, pas la médiane : d'où la sensibilité de la MSE aux valeurs
extrêmes.
