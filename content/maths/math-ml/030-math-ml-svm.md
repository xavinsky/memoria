---
title: "SVM : marge, problème dual et noyau"
notations: true
---

Frontière : $w^\top x + b = 0$. Modèle : [SVM](#ml-svm-margin).

::::derivation {start=1}

:::step La distance d'un point à la frontière

$w$ est perpendiculaire à la frontière. On part d'un point $x$ et on rejoint sa projection $x_0$ en suivant $w$ :
$x = x_0 + d\, w/\lVert w \rVert$. On applique $f$, sachant que $f(x_0) = 0$ :

```math
f(x) = d\, \lVert w \rVert
\qquad\Longrightarrow\qquad
d = \frac{w^\top x + b}{\lVert w \rVert}
```
:::

:::step La largeur de la marge

On fixe l'échelle de $w$ pour que les points les plus proches vérifient $f(x) = \pm 1$. Chacun est à $1/\lVert w\rVert$
de la frontière, donc la marge mesure $2/\lVert w \rVert$. La maximiser revient à :

```math
\min_{w,b}\; \tfrac12 \lVert w \rVert^2 \quad \text{avec} \quad y_i(w^\top x_i + b) \geq 1
```
:::

:::step La marge souple

On autorise un écart $\xi_i \geq 0$, payé $C\,\xi_i$ : $y_i f(x_i) \geq 1 - \xi_i$. Le plus petit $\xi_i$ possible est
$\max(0,\, 1 - y_i f(x_i))$ : c'est la **hinge loss**.
:::

:::step Le problème dual

On associe à chaque contrainte un poids $\lambda_i$ et on annule les dérivées en $w$ et $b$ :

```math
w = \sum_i \lambda_i y_i x_i \qquad\qquad \sum_i \lambda_i y_i = 0
```

En reportant, il reste à maximiser, avec $0 \leq \lambda_i \leq C$ :

```math
\sum_i \lambda_i - \tfrac12 \sum_{i,j} \lambda_i \lambda_j\, y_i y_j\, (x_i^\top x_j)
```

Les $\lambda_i$ sont nuls sauf pour les **vecteurs supports**.
:::

:::step L'astuce du noyau

Les données n'apparaissent que par des produits scalaires $x_i^\top x_j$, y compris à la prédiction :

```math
f(x) = \sum_i \lambda_i y_i\, (x_i^\top x) + b
```

On peut remplacer chaque produit par $K(x_i, x_j) = \varphi(x_i)^\top \varphi(x_j)$ sans jamais calculer $\varphi$.
:::

::::

### Vérifier un noyau : le polynôme de degré 2

Avec $a = (a_1, a_2)$ et $b = (b_1, b_2)$ :

```math
(a^\top b)^2 = a_1^2 b_1^2 + 2\,a_1 a_2 b_1 b_2 + a_2^2 b_2^2 = \varphi(a)^\top \varphi(b)
\quad\text{avec}\quad \varphi(a) = (a_1^2,\; \sqrt2\, a_1 a_2,\; a_2^2)
```

Pour $a = (1,2)$ et $b = (3,1)$ : $(a^\top b)^2 = 5^2 = 25$, et $\varphi(a)^\top\varphi(b) = 9 + 12 + 4 = 25$.
