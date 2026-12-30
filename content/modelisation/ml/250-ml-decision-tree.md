---
title: Arbre de décision — Gini & croissance
subgroup: Modèles
subsubgroup: Arbres & ensembles
notations: true
---

[[NP:DecisionTreeClassifier]] · [[NP:DecisionTreeRegressor]]

Un arbre pose une suite de **questions oui/non** sur les variables (« la surface est-elle inférieure à 50 ? ») et donne
une réponse au bout de chaque chemin. Il sert en classification comme en régression et capte des relations non
linéaires.

![Un arbre et le découpage qu'il produit](../../diagrams/ml-tree.svg)

Chaque question est une coupure droite, parallèle à un axe. Une **feuille** prédit la classe majoritaire de ses points
(ou leur moyenne en régression).

### Mesurer le désordre d'un nœud

```math
Gini = 1 - \sum_{c} p_c^2
\qquad\qquad
Entropie = -\sum_{c} p_c \log_2 p_c
```

$p_c$ est la proportion de la classe $c$ dans le nœud. Les deux valent 0 pour un nœud **pur** (une seule classe) et
sont maximales quand les classes sont à parts égales. [D'où viennent ces formules](#math-ml-impurete).

### Choisir une coupure : un exemple

Un nœud contient 6 points A et 4 points B. Une question les sépare en (5 A, 0 B) et (1 A, 4 B).

| Nœud | Gini | Entropie |
|---|---|---|
| départ : 6 A, 4 B | $1 - 0{,}6^2 - 0{,}4^2 = 0{,}48$ | 0,971 |
| gauche : 5 A | 0 | 0 |
| droite : 1 A, 4 B | $1 - 0{,}2^2 - 0{,}8^2 = 0{,}32$ | 0,722 |
| moyenne des deux (5 et 5 points) | 0,16 | 0,361 |
| **gain** | **0,32** | **0,610** |

L'algorithme calcule ce gain pour toutes les coupures possibles et garde la meilleure.

### L'algorithme

1. Partir de la racine, avec tous les points.
2. Pour chaque variable et chaque seuil possible, couper le nœud en deux et calculer l'impureté moyenne des enfants,
   pondérée par leur nombre de points.
3. Garder la coupure au plus grand gain.
4. Recommencer sur chaque enfant.
5. S'arrêter quand le nœud est pur ou qu'une limite est atteinte (profondeur, nombre de points).

Il est **glouton** : il choisit la meilleure coupure du moment, sans revenir en arrière. En régression, l'impureté est
remplacée par la somme des carrés des écarts à la moyenne du nœud.

> [!WARNING]
> **Sans limite, un arbre apprend les données par cœur.** Régler `max_depth`, `min_samples_split` ou
> `min_samples_leaf`.

:::compare
- **Avantages** : pas de mise à l'échelle, lisible, capte le non linéaire, donne `feature_importances_`
- **Limites** : instable (quelques points changent l'arbre), coupures parallèles aux axes, pas d'extrapolation
:::

> [!WARNING]
> `feature_importances_` **favorise les variables à nombreuses valeurs**, qui offrent plus de seuils. Préférer
> `permutation_importance` sur un jeu de validation.

> [!TIP]
> `predict_proba()` donne la proportion des classes dans la feuille, pas une probabilité calibrée.
