---
title: Valeurs propres, SVD & rang faible
---

```math
A v = \lambda v
```

**Vecteur propre** $v$ d'une matrice carrée $A$ : une direction que $A$ ne fait qu'étirer, d'un facteur $\lambda$, la **valeur propre** (`np.linalg.eig`, ou `eigh` pour une matrice symétrique).

```math
X = U\,\Sigma\,V^\top
```

**SVD (décomposition en valeurs singulières)** (`np.linalg.svd`) — vaut pour toute matrice, carrée ou non : $U$ et $V$ ont des colonnes orthonormées, $\Sigma$ est diagonale avec des **valeurs singulières** $\sigma_i \ge 0$ classées par ordre décroissant.

```math
\dfrac{X^\top X}{n-1} = V\,\dfrac{\Sigma^2}{n-1}\,V^\top \qquad (X \text{ centrée})
```

**Lien avec la [PCA](#ml-pca)** : les composantes principales sont les colonnes de $V$, vecteurs propres de la matrice de covariance ; la variance portée par chacune vaut $\sigma_i^2/(n-1)$.

```math
X_k = \sum_{i=1}^{k} \sigma_i\,u_i v_i^\top
```

**Approximation de rang faible** — ne garder que les $k$ plus grandes valeurs singulières donne la meilleure matrice de rang $k$ pour l'erreur au carré (théorème d'Eckart-Young). Le **rang** est le nombre de directions indépendantes (`np.linalg.matrix_rank`).

> [!TIP]
> 👉 **[LoRA](#aieng-llm-adapt)** repose sur le rang faible : la mise à jour d'une matrice de poids 4096 × 4096 (16,8 millions de valeurs) est remplacée par le produit $BA$ de deux matrices de rang 16 (131 072 valeurs entraînées).
