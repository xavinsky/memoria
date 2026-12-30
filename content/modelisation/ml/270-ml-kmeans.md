---
title: K-Means — Clustering
subgroup: Modèles
subsubgroup: Clustering & anomalies
notations: true
---

[[P:KMeans]]

K-means range les points en **K groupes**, sans étiquettes : les groupes ne sont pas connus à l'avance. Chaque groupe
est résumé par son centre (*centroïde*).

![Les étapes de K-means](../../diagrams/ml-kmeans.svg)

### L'algorithme

1. Choisir K, et placer K centres de départ (**k-means++** : éloignés les uns des autres).
2. Affecter chaque point au centre le plus proche.
3. Déplacer chaque centre à la moyenne de ses points.
4. Recommencer en 2 tant que des points changent de groupe.

### Ce qu'il minimise

```math
inertie = \sum_{j=1}^{K}\sum_{x_i \in C_j} \lVert x_i - \mu_j \rVert^2
```

$C_j$ est le groupe $j$, $\mu_j$ son centre. L'inertie baisse à chaque étape : [démonstration](#math-ml-kmeans).

### Exemple

Six nombres $\{1, 2, 3, 8, 9, 10\}$, $K = 2$, centres de départ 1 et 2.

| Tour | Groupes | Nouveaux centres | Inertie |
|---|---|---|---|
| 1 | {1} et {2, 3, 8, 9, 10} | 1 et 6,4 | 53,2 |
| 2 | {1, 2, 3} et {8, 9, 10} | 2 et 9 | 4 |
| 3 | inchangés : arrêt | 2 et 9 | 4 |

### Choisir K

L'inertie baisse toujours quand K augmente : on cherche le **coude** de la courbe. Le **score de silhouette** complète :

```math
s_i = \frac{b_i - a_i}{\max(a_i,\, b_i)}
```

$a_i$ est la distance moyenne du point aux membres de son groupe, $b_i$ à ceux du groupe voisin le plus proche. Entre
−1 et 1 ; près de 1, le point est bien placé (`silhouette_score`).

> [!WARNING]
> **Mettre les variables à l'échelle**. Le résultat est un minimum **local** qui dépend du départ : `n_init` relance
> plusieurs fois. Les groupes trouvés sont à peu près sphériques.

> [!TIP]
> `.predict()` range un nouveau point dans les groupes trouvés. Usages : segmentation, exploration, pré-étiquetage.
