---
title: Astuce du noyau (kernel trick) — rendre les données linéairement séparables
subgroup: Modèles
subsubgroup: SVM & noyaux
notations: true
---

Quand aucune droite ne sépare les classes, on ajoute des variables calculées à partir des premières : les données
deviennent séparables dans un espace plus grand.

![De l'anneau à la droite](../../diagrams/ml-kernel-trick.svg)

Cette transformation s'appelle $\varphi$. La calculer explicitement peut être très coûteux.

**L'astuce du noyau** : le SVM n'utilise les données que par des produits scalaires entre paires de points. On remplace
chacun par une **similarité** $K(a,b)$, qui vaut le produit scalaire dans l'espace transformé sans jamais le
construire. [Démonstration](#math-ml-svm).

| Noyau | $K(a,b)$ | Frontière | Réglages |
|---|---|---|---|
| linear | $a^\top b$ | droite | C |
| poly | $(\gamma\, a^\top b + r)^d$ | courbe polynomiale | degré $d$, $\gamma$, $r$ |
| rbf | $\exp(-\gamma \lVert a-b \rVert^2)$ | quelconque | $\gamma$ |
| sigmoid | $\tanh(\gamma\, a^\top b + r)$ | peu utilisé | $\gamma$, $r$ |

### Lire le noyau RBF

Deux points identiques ont une similarité de 1, qui tombe vers 0 quand ils s'éloignent. Avec $\gamma = 1$ :

| Distance | 0 | 1 | 2 |
|---|---|---|---|
| $K$ | 1 | 0,368 | 0,018 |

$\gamma$ grand : chaque point n'influence que son voisinage immédiat, la frontière se tortille (overfitting).
$\gamma$ petit : influence large, frontière lisse.

```
SVC(**kernel**='rbf', C=1, gamma='scale')
```

> [!TIP]
> **PolynomialFeatures** ajoute explicitement les termes $a^2$, $b^2$, $ab$ : c'est la même idée, utilisable avec tout
> modèle linéaire, à associer à une [régularisation](#ml-regularization).
