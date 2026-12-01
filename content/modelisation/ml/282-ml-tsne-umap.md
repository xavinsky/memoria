---
title: t-SNE & UMAP — visualiser en 2D
subgroup: Modèles
subsubgroup: Réduction de dimension
---

[[NP:TSNE]] (scikit-learn) · [[NP:UMAP]] (umap-learn)

Réductions de dimension **non linéaires** : elles rapprochent en 2D les points voisins dans l'espace d'origine, là où la [PCA](#ml-pca) ne fait que des projections linéaires.

:::compare
- **t-SNE** : surtout pour la visualisation ; `perplexity` règle la taille du voisinage ; `TSNE` de scikit-learn n'a pas de `transform` pour de nouveaux points
- **UMAP** : bibliothèque `umap-learn` ; plus rapide sur de gros volumes et sait projeter de nouveaux points ; `n_neighbors` et `min_dist` règlent l'aspect
:::

> [!WARNING]
> Sur la carte, la **taille** des groupes et la **distance entre groupes** ne s'interprètent pas, et un réglage différent change le dessin : c'est un outil d'exploration, pas une preuve de structure.
