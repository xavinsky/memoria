---
title: PCA — Réduction de dimension
subgroup: Modèles
subsubgroup: Réduction de dimension
notations: true
---

[[P:PCA]]

La **PCA** (analyse en composantes principales) résume beaucoup de variables par quelques-unes, les **composantes** :
des mélanges des variables d'origine, choisis pour garder le plus de dispersion possible.

![Les deux composantes d'un nuage](../../diagrams/ml-pca.svg)

```math
Z_1 = a_{11}X_1 + a_{12}X_2 + \dots + a_{1p}X_p
```

PC1 est la direction de plus grande variance ; PC2, la meilleure parmi les directions perpendiculaires ; et ainsi de
suite. Les composantes sont non corrélées entre elles.

### L'algorithme

1. Centrer chaque variable, et la réduire si les unités diffèrent (`StandardScaler`).
2. Calculer la matrice de covariance $\Sigma = X^\top X / (n-1)$.
3. Trouver ses vecteurs propres, triés par valeur propre décroissante : ce sont les composantes.
4. Projeter les points sur les $k$ premières.

[Pourquoi les vecteurs propres](#math-ml-pca). En pratique, le calcul passe par la [SVD](#algebre-svd).

### Exemple

Cinq points centrés : $(-2,-1)$, $(-1,-1)$, $(0,0)$, $(1,1)$, $(2,1)$.

```math
\Sigma = \begin{pmatrix} 2{,}5 & 1{,}5 \\ 1{,}5 & 1 \end{pmatrix}
\qquad \lambda_1 \approx 3{,}43 \qquad \lambda_2 \approx 0{,}07
```

PC1 $= (0{,}85 ; 0{,}53)$ porte $3{,}43 / 3{,}50 = 97{,}9\,\%$ de la variance : une seule coordonnée suffit presque à
décrire chaque point.

### Choisir le nombre de composantes

`pca.explained_variance_ratio_` donne la part de chacune ; `PCA(n_components=0.95)` garde de quoi couvrir 95 %.

> [!WARNING]
> `PCA` **centre** les données mais ne les réduit pas : sans mise à l'échelle, la variable aux plus grands nombres
> devient à elle seule la première composante.

:::compare
- **Gains** : données compressées, entraînement plus rapide, moins d'overfitting, visualisation en 2D
- **Coûts** : composantes difficiles à interpréter, information perdue, structures **linéaires** seulement
:::

> [!TIP]
> Pour des structures courbes : [t-SNE et UMAP](#ml-tsne-umap) (visualisation) ou Kernel PCA
> ([noyaux](#ml-svm-kernels)).
