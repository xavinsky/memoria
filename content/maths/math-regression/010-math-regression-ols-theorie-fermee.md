---
title: Régression linéaire (OLS) — solution mathématique
notations: true
---

On cherche les coefficients qui rendent la somme des carrés des écarts la plus petite (*moindres carrés ordinaires*,
OLS). Le modèle, en écriture matricielle :

```math
y = X\beta + u
```

$y$ a $n$ lignes, $X$ a $n$ lignes et $p+1$ colonnes (dont la colonne de 1), $\beta$ a $p+1$ lignes et $u$ contient les
erreurs. Résultat à démontrer, quand les colonnes de $X$ sont indépendantes :

```math
\hat\beta = (X^\top X)^{-1} X^\top y
```

::::derivation {start=1}

:::step Écrire ce qu'on veut minimiser

La somme des carrés des résidus (SSR) est le produit du vecteur des écarts par lui-même :

```math
SSR(\beta) = \sum_{i=1}^n (y_i - \hat y_i)^2 = \lVert y - X\beta \rVert^2 = (y - X\beta)^\top (y - X\beta)
```

Minimiser la SSR ou la MSE revient au même : $MSE = SSR / n$, et diviser par $n$ ne déplace pas le minimum.
:::

:::step Développer le produit

On utilise $(X\beta)^\top = \beta^\top X^\top$ :

```math
SSR(\beta) = y^\top y - y^\top X\beta - \beta^\top X^\top y + \beta^\top X^\top X \beta
```

$y^\top X\beta$ est un simple nombre : il est égal à sa transposée $\beta^\top X^\top y$. Les deux termes du milieu
s'additionnent :

```math
SSR(\beta) = y^\top y - 2\,\beta^\top X^\top y + \beta^\top X^\top X \beta
```
:::

:::step Dériver par rapport aux coefficients

Posons $a = X^\top y$ et $M = X^\top X$, une matrice symétrique. On dérive par rapport à un coefficient $\beta_j$ :

```math
\frac{\partial}{\partial \beta_j} \Big( \sum_k \beta_k a_k \Big) = a_j
\qquad
\frac{\partial}{\partial \beta_j} \Big( \sum_k \sum_l \beta_k M_{kl} \beta_l \Big) = \sum_l M_{jl}\beta_l + \sum_k \beta_k M_{kj} = 2\,(M\beta)_j
```

Le même gradient, obtenu terme par terme avec un exemple chiffré : [règle de la chaîne sur la SSR](#math-regression-ssr-chain-rule).

Le terme $y^\top y$ ne dépend pas de $\beta$. En rangeant toutes les dérivées dans un vecteur, le gradient est :

```math
\nabla SSR(\beta) = -2\,X^\top y + 2\,X^\top X \beta = -2\,X^\top (y - X\beta)
```
:::

:::step Annuler le gradient : les équations normales

Au minimum, la pente est nulle dans toutes les directions :

```math
X^\top X \hat\beta = X^\top y
```

Lu autrement, $X^\top (y - X\hat\beta) = 0$ : au minimum, les résidus sont orthogonaux à chaque colonne de $X$. La
colonne de 1 donne en particulier des résidus de somme nulle.
:::

:::step Isoler les coefficients

$X^\top X$ est inversible quand les colonnes de $X$ sont indépendantes. En effet, si $X^\top X v = 0$, alors
$v^\top X^\top X v = \lVert Xv \rVert^2 = 0$, donc $Xv = 0$, ce qui impose $v = 0$. On multiplie alors à gauche par
l'inverse :

```math
\hat\beta = (X^\top X)^{-1} X^\top y
```
:::

:::step Vérifier que c'est bien un minimum

Un gradient nul pourrait aussi désigner un maximum. Pour n'importe quel autre $\beta$ :

```math
y - X\beta = (y - X\hat\beta) - X(\beta - \hat\beta)
```

En élevant au carré, le double produit vaut $-2\,(\beta - \hat\beta)^\top X^\top (y - X\hat\beta)$, nul d'après les
équations normales. Il reste :

```math
SSR(\beta) = SSR(\hat\beta) + \lVert X(\beta - \hat\beta) \rVert^2 \;\geq\; SSR(\hat\beta)
```

Aucun $\beta$ ne fait mieux que $\hat\beta$, et l'égalité n'a lieu que pour $\beta = \hat\beta$. **C'est le minimum, et
il est unique.** $\qquad\blacksquare$
:::

::::

### Avec une seule variable

Il n'y a que deux coefficients, et les équations normales se résolvent à la main :

```math
\sum_i (y_i - \beta_0 - \beta_1 x_i) = 0 \qquad\qquad \sum_i x_i \,(y_i - \beta_0 - \beta_1 x_i) = 0
```

La première donne $\beta_0 = \bar y - \beta_1 \bar x$. En la reportant dans la seconde :

```math
\hat\beta_1 = \frac{\sum_i (x_i - \bar x)(y_i - \bar y)}{\sum_i (x_i - \bar x)^2}
\qquad\qquad
\hat\beta_0 = \bar y - \hat\beta_1 \bar x
```

Sur les 13 points des dessins de la [régression linéaire](#ml-linear-regression) : $\bar x \approx 4{,}83$,
$\bar y \approx 4{,}92$, $\hat\beta_1 = 80{,}75 / 97{,}51 \approx 0{,}83$ et $\hat\beta_0 \approx 0{,}92$. La pente 0,83
est bien celle que la descente de gradient approche.

### Exemple d'application

La formule se calcule en une suite d'opérations, sans boucle ni essais. Sur quatre points :

| $x$ | $y$ |
|---|---|
| 1 | 2 |
| 2 | 3 |
| 3 | 5 |
| 4 | 6 |

**1. Construire $X$ et $y$.** À $x$ s'ajoute une colonne de 1, pour la constante $\beta_0$.

```math
X = \begin{pmatrix}1 & 1\\ 1 & 2\\ 1 & 3\\ 1 & 4\end{pmatrix}
\qquad
y = \begin{pmatrix}2\\ 3\\ 5\\ 6\end{pmatrix}
```

**2. Calculer $X^\top X$ et $X^\top y$.** Ce ne sont que des sommes.

```math
X^\top X = \begin{pmatrix}n & \sum x_i\\ \sum x_i & \sum x_i^2\end{pmatrix} = \begin{pmatrix}4 & 10\\ 10 & 30\end{pmatrix}
\qquad
X^\top y = \begin{pmatrix}\sum y_i\\ \sum x_i y_i\end{pmatrix} = \begin{pmatrix}16\\ 47\end{pmatrix}
```

**3. Inverser $X^\top X$.** Pour un tableau 2 × 2, on échange les termes de la diagonale, on change le signe des deux
autres et on divise par le déterminant, $4 \times 30 - 10 \times 10 = 20$.

```math
(X^\top X)^{-1} = \frac{1}{20}\begin{pmatrix}30 & -10\\ -10 & 4\end{pmatrix}
```

**4. Multiplier les deux résultats.**

```math
\hat\beta = \frac{1}{20}\begin{pmatrix}30 & -10\\ -10 & 4\end{pmatrix}\begin{pmatrix}16\\ 47\end{pmatrix}
= \frac{1}{20}\begin{pmatrix}10\\ 28\end{pmatrix} = \begin{pmatrix}0{,}5\\ 1{,}4\end{pmatrix}
```

Le modèle est $\hat y = 0{,}5 + 1{,}4\,x$ : pour $x = 5$, il prédit 7,5.

Avec plusieurs variables, les étapes sont les mêmes sur un tableau plus grand.

### En pratique

`.fit()` calcule le même résultat **sans inverser** $X^\top X$ (décomposition SVD : `lstsq` dans scikit-learn,
pseudo-inverse dans statsmodels), ce qui est plus stable numériquement. L'écriture en formule `y ~ x1 + x2` est
décrite dans [statsmodels, Syntaxes](#syn-regression-ols-fit).

> [!WARNING]
> **Condition d'existence de la formule** : $(X^\top X)^{-1}$ n'existe que si $X$ est de rang plein, c'est-à-dire sans
> colonne combinaison des autres. Sinon (variables parfaitement colinéaires), plusieurs $\beta$ donnent la même SSR
> minimale. À vérifier avec `np.linalg.matrix_rank(X)`, et à relier au *Cond. No.* de `.summary()`.
