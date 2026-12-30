---
title: KNN — K-Nearest Neighbors
subgroup: Modèles
subsubgroup: Voisins & similarité
notations: true
---

[[NP:KNeighborsClassifier]] · [[NP:KNeighborsRegressor]]

Pour prédire un nouveau point, on regarde les **K exemples les plus proches** et on reprend leur réponse. Il n'y a pas
de formule apprise : le modèle, ce sont les données.

![Le choix de K change la réponse](../../diagrams/ml-knn.svg)

### L'algorithme

1. Calculer la distance du nouveau point à **tous** les exemples.
2. Garder les K plus proches.
3. Classification : prendre la classe majoritaire (la proportion sert de probabilité).
4. Régression : prendre la moyenne, éventuellement pondérée par l'inverse de la distance.

### Les distances

```math
d_{euclidienne}(a,b) = \sqrt{\sum_{j=1}^p (a_j - b_j)^2}
\qquad
d_{Manhattan}(a,b) = \sum_{j=1}^p \lvert a_j - b_j \rvert
```

Entre $a = (1, 2)$ et $b = (4, 6)$ : distance euclidienne $\sqrt{9 + 16} = 5$, Manhattan $3 + 4 = 7$.

:::compare
- **K petit** : frontière découpée, sensible à un point isolé (overfitting)
- **K grand** : frontière lisse, le voisinage se dilue (underfitting)
:::

K se choisit par [validation croisée](#ml-cross-validation-concept).

### La malédiction de la dimension

Des points répartis uniformément dans un cube de côté 1 : pour que le voisinage d'un point contienne 10 % d'entre eux,
il lui faut un cube de côté $0{,}1^{1/p}$.

| Nombre de variables $p$ | 1 | 2 | 10 | 100 |
|---|---|---|---|---|
| Côté nécessaire | 0,10 | 0,32 | 0,79 | 0,98 |

En grande dimension, les « voisins » sont à l'autre bout des données. Réduire la dimension avant
([PCA](#ml-pca), [sélection de variables](#ml-feature-selection-concept)).

> [!WARNING]
> **Mettre les variables à la même échelle** ([Feature Scaling](#ml-scaling-choice)), sinon la plus grande écrase les
> autres dans la distance.

> [!TIP]
> `.fit()` ne fait que stocker les données : tout le coût est à la prédiction.
