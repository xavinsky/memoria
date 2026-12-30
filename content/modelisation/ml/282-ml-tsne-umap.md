---
title: t-SNE & UMAP — visualiser en 2D
subgroup: Modèles
subsubgroup: Réduction de dimension
notations: true
---

[[NP:TSNE]] (scikit-learn) · [[NP:UMAP]] (umap-learn)

Dessiner en 2D des données à nombreuses variables, en gardant **voisins** les points qui l'étaient. Contrairement à la
[PCA](#ml-pca), la transformation n'est pas linéaire.

![Des voisinages conservés](../../diagrams/ml-tsne.svg)

### Le principe de t-SNE

1. Dans l'espace d'origine, transformer les distances en probabilités d'être voisins, $p_{ij}$ (courbe en cloche,
   dont la largeur est réglée par `perplexity`).
2. Placer les points au hasard en 2D et y calculer les mêmes probabilités, $q_{ij}$, avec une courbe à queue plus
   épaisse.
3. Déplacer les points par [descente de gradient](#ml-gradient-descent) pour que les $q_{ij}$ ressemblent aux $p_{ij}$.

La ressemblance se mesure par la [divergence KL](#proba-entropie-kl) :

```math
KL = \sum_{i \neq j} p_{ij} \log \frac{p_{ij}}{q_{ij}}
\qquad\qquad
q_{ij} = \frac{(1 + \lVert y_i - y_j \rVert^2)^{-1}}{\sum_{k \neq l} (1 + \lVert y_k - y_l \rVert^2)^{-1}}
```

$y_i$ est la position du point $i$ sur la carte. Séparer deux vrais voisins coûte cher ($p$ grand, $q$ petit) ;
rapprocher deux points éloignés coûte peu : la carte préserve le **local**.

:::compare
- **t-SNE** : pour la visualisation ; `perplexity` règle la taille du voisinage ; pas de `transform` pour de nouveaux points
- **UMAP** : même idée sur un graphe de voisins ; plus rapide, sait projeter de nouveaux points ; réglages `n_neighbors` et `min_dist`
:::

> [!WARNING]
> Sur la carte, la **taille** des groupes et la **distance entre groupes** ne s'interprètent pas, et un autre réglage
> change le dessin : c'est un outil d'exploration, pas une preuve de structure.
