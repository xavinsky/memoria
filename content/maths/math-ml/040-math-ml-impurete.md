---
title: "Gini et entropie : mesurer le désordre"
notations: true
---

$p_c$ est la proportion de la classe $c$ dans un nœud, avec $\sum_c p_c = 1$. Modèle :
[Arbre de décision](#ml-decision-tree).

## Gini : la probabilité de se tromper

On tire un point du nœud, et on lui attribue une classe tirée selon les mêmes proportions. La probabilité que ce soit
la bonne pour la classe $c$ est $p_c \times p_c$. La probabilité de se tromper vaut donc :

```math
Gini = 1 - \sum_c p_c^2 = \sum_c p_c (1 - p_c)
```

## Entropie : la surprise moyenne

Apprendre qu'un événement de probabilité $p$ s'est produit apporte $-\log_2 p$ bits d'information : d'autant plus qu'il
était improbable. L'entropie en est la moyenne ([Entropie et KL](#proba-entropie-kl)) :

```math
H = -\sum_c p_c \log_2 p_c
```

## Pourquoi un nœud pur vaut 0 et un partage égal est le pire

Avec deux classes, $p$ et $1-p$ :

```math
Gini(p) = 2p(1-p)
\qquad
\frac{d\,Gini}{dp} = 2 - 4p
```

La fonction vaut 0 en $p=0$ et $p=1$, monte jusqu'à $p = 0{,}5$ où sa dérivée s'annule (maximum 0,5), puis redescend.
L'entropie a la même forme, avec un maximum de 1 bit.

## Pourquoi le gain n'est jamais négatif

Les deux fonctions sont **concaves**. Le nœud parent a pour proportions la moyenne pondérée de celles de ses enfants,
et la valeur d'une fonction concave en une moyenne est au moins la moyenne de ses valeurs : couper ne peut pas
augmenter l'impureté moyenne.
