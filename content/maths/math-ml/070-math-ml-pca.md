---
title: "PCA : les composantes sont des vecteurs propres"
notations: true
---

$X$ est centrée et $\Sigma = X^\top X / (n-1)$ est sa matrice de covariance. Modèle : [PCA](#ml-pca).

::::derivation {start=1}

:::step La variance dans une direction

On projette les points sur un vecteur $v$ de longueur 1. Les coordonnées sont $Xv$, de variance :

```math
Var(Xv) = \frac{(Xv)^\top (Xv)}{n-1} = v^\top \Sigma\, v
```
:::

:::step La maximiser sous contrainte

Sans contrainte, allonger $v$ suffirait. On impose $v^\top v = 1$ avec un multiplicateur de Lagrange $\lambda$ :

```math
\mathcal{L}(v, \lambda) = v^\top \Sigma v - \lambda\,(v^\top v - 1)
```
:::

:::step Annuler le gradient

```math
2\Sigma v - 2\lambda v = 0
\qquad\Longrightarrow\qquad
\Sigma v = \lambda v
```

$v$ est un **vecteur propre** de $\Sigma$, et $\lambda$ sa valeur propre.
:::

:::step Choisir le bon

La variance obtenue vaut $v^\top \Sigma v = \lambda\, v^\top v = \lambda$. La plus grande dispersion est donc donnée par
la **plus grande valeur propre**. Les composantes suivantes s'obtiennent de même, perpendiculaires aux précédentes.
:::

::::

La somme des valeurs propres est la variance totale : $\lambda_j / \sum_k \lambda_k$ est la part expliquée par la
composante $j$.

### Avec deux variables

Les valeurs propres de $\begin{pmatrix} a & b \\ b & c \end{pmatrix}$ sont les racines de
$(a-\lambda)(c-\lambda) - b^2 = 0$. Pour $a = 2{,}5$, $b = 1{,}5$, $c = 1$ :
$\lambda^2 - 3{,}5\lambda + 0{,}25 = 0$, soit $\lambda \approx 3{,}43$ ou $0{,}07$.
