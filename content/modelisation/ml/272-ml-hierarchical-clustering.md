---
title: Clustering hiérarchique — dendrogramme
subgroup: Modèles
subsubgroup: Clustering & anomalies
notations: true
---

[[NP:AgglomerativeClustering]]

Au lieu de fixer le nombre de groupes, on construit **l'arbre de toutes les fusions**, puis on le coupe à la hauteur
voulue.

![Dendrogramme](../../diagrams/ml-dendrogram.svg)

### L'algorithme

1. Chaque point est un groupe à lui seul.
2. Fusionner les deux groupes les plus proches.
3. Recommencer jusqu'à n'avoir qu'un groupe.

### La distance entre deux groupes (*linkage*)

| Linkage | Distance retenue |
|---|---|
| single | les deux points les plus proches |
| complete | les deux points les plus éloignés |
| average | la moyenne des distances |
| **ward** | la hausse d'inertie que provoque la fusion |

Pour Ward, la fusion des groupes $A$ et $B$, de tailles $n_A$, $n_B$ et de centres $\mu_A$, $\mu_B$, coûte :

```math
\Delta(A, B) = \frac{n_A\, n_B}{n_A + n_B} \lVert \mu_A - \mu_B \rVert^2
```

C'est exactement la hausse de l'inertie de [K-means](#ml-kmeans).

### Exemple

Les nombres $\{1, 2, 5, 6, 12\}$ :

| Fusion | Coût $\Delta$ |
|---|---|
| 1 avec 2 | 0,5 |
| 5 avec 6 | 0,5 |
| {1, 2} avec {5, 6} | 16 (contre 28,2 pour {5, 6} avec 12) |
| {1, 2, 5, 6} avec 12 | 57,8 |

La somme des coûts, 74,8, est la somme des carrés des écarts à la moyenne générale. La grande marche entre 16 et 57,8
suggère deux groupes.

> [!WARNING]
> L'algorithme est **glouton** : une fusion n'est jamais défaite. Il garde en mémoire les distances entre tous les
> points, ce qui le réserve aux jeux de taille modeste.
