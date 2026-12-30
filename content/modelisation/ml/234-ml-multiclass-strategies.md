---
title: Stratégies multiclasse (One-vs-Rest vs One-vs-One)
subgroup: Modèles
subsubgroup: Modèles linéaires
notations: true
---

[[NP:OneVsRestClassifier]] · [[NP:OneVsOneClassifier]]

Certains classifieurs ne savent séparer que **deux** classes. Pour en traiter $k$, on combine plusieurs modèles
binaires, ou on emploie un modèle qui calcule les $k$ probabilités d'un coup.

![One-vs-Rest et One-vs-One](../../diagrams/ml-multiclass.svg)

### Les deux combinaisons

| | One-vs-Rest | One-vs-One |
|---|---|---|
| Modèles entraînés | $k$ | $k(k-1)/2$ (45 pour 10 classes) |
| Données de chacun | tout le jeu | les deux classes concernées |
| Prédiction | la classe au plus fort score | la classe qui gagne le plus de duels |
| Point faible | classes déséquilibrées dans chaque modèle | beaucoup de modèles, égalités possibles |

### Le modèle à k sorties : softmax

Une somme pondérée $z_c = x\beta_c$ par classe, puis le **softmax** les transforme en probabilités qui somment à 1 :

```math
\hat p_c = \frac{e^{z_c}}{\sum_{j=1}^{k} e^{z_j}}
```

Avec des scores $z = (2 ; 1 ; 0)$ : les exponentielles valent $(7{,}39 ; 2{,}72 ; 1)$, de somme 11,11, et les
probabilités $(0{,}665 ; 0{,}245 ; 0{,}090)$. Avec deux classes, on retrouve la [sigmoïde](#math-regression-sigmoide) :
[démonstration](#math-ml-softmax).

> [!TIP]
> `LogisticRegression` est **multinomiale** (softmax) avec le solveur par défaut `lbfgs` ; `SVC` entraîne en **OvO** en
> interne. `OneVsRestClassifier` et `OneVsOneClassifier` servent à imposer une stratégie.
