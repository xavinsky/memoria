---
title: SVM — marge maximale et marge souple (soft margin)
subgroup: Modèles
subsubgroup: SVM & noyaux
notations: true
---

[[NP:SVC]] · [[NP:SVR]]

Quand deux classes sont séparables, une infinité de droites les séparent. Le SVM choisit celle qui laisse **la plus
large bande vide** entre les deux : la marge maximale.

![Marge maximale](../../diagrams/ml-svm-margin.svg)

### Le modèle

```math
f(x) = w^\top x + b
\qquad\qquad
\text{classe prédite} = \text{signe de } f(x)
```

Les classes sont notées $y = -1$ et $y = +1$. $w$ fixe l'orientation de la frontière, $b$ sa position. La marge a pour
largeur $2 / \lVert w \rVert$ : l'élargir, c'est **rendre $w$ le plus petit possible** en gardant chaque point du bon
côté, $y_i f(x_i) \geq 1$. Les points qui touchent la marge sont les **vecteurs supports** : eux seuls fixent la droite.

### Exemple

Deux points d'appui, $(1,1)$ de classe $-1$ et $(3,3)$ de classe $+1$ : la solution est $w = (0{,}5 ; 0{,}5)$ et
$b = -2$. On vérifie $f(1,1) = -1$, $f(3,3) = +1$, et la marge $2/\lVert w\rVert \approx 2{,}83$ est la distance entre
les deux points. Un point $(4,3)$ donne $f = 1{,}5 > 1$ : bien classé, hors de la marge, sans influence.

### Marge souple

En pratique les classes se mélangent. Chaque point mal placé coûte alors sa **hinge loss** :

```math
\min_{w,b} \; \tfrac12 \lVert w \rVert^2 + C \sum_i \max\big(0,\; 1 - y_i f(x_i)\big)
```

| Point de classe +1 | $f(x)$ | Perte |
|---|---|---|
| au-delà de la marge | 1,5 | 0 |
| dans la marge, bon côté | 0,25 | 0,75 |
| mauvais côté | −0,25 | 1,25 |

:::compare
- **C grand** : les erreurs coûtent cher, marge étroite, risque d'overfitting
- **C petit** : marge large, plus d'erreurs tolérées ; C joue le rôle de 1/α dans la [régularisation](#ml-regularization)
:::

### Un algorithme d'entraînement

Pour un SVM linéaire, on peut descendre le gradient de cette perte point par point :

1. Partir de $w = 0$, $b = 0$.
2. Prendre un point et calculer $y_i f(x_i)$.
3. S'il vaut au moins 1 : seulement réduire $w$, $w \leftarrow (1-\eta)\,w$.
4. Sinon : réduire $w$ **et** le déplacer vers le point, $w \leftarrow (1-\eta)\,w + \eta\, C\, y_i x_i$ et
   $b \leftarrow b + \eta\, C\, y_i$.
5. Recommencer sur tous les points jusqu'à stabilité.

`SVC` utilise un autre algorithme, **SMO**, sur le [problème dual](#math-ml-svm), qui permet les noyaux.

> [!WARNING]
> Mettre les variables à la même échelle avant tout SVM ([Feature Scaling](#syn-ml-scaling)) : la marge est une distance.
