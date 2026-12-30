---
title: Méthodes d'ensemble — bagging, boosting, stacking
subgroup: Modèles
subsubgroup: Arbres & ensembles
notations: true
---

[[NP:RandomForestClassifier]] · [[NP:RandomForestRegressor]] · [[NP:BaggingClassifier]] · [[NP:AdaBoostClassifier]] · [[NP:GradientBoostingClassifier]] · [[NP:XGBRegressor]] · [[NP:VotingClassifier]] · [[NP:StackingClassifier]]

Un **ensemble** combine plusieurs modèles (souvent des arbres) pour faire mieux qu'un seul.

![Bagging et boosting](../../diagrams/ml-ensembles.svg)

| | Bagging | Boosting | Stacking |
|---|---|---|---|
| Construction | en parallèle | en série | modèles différents, puis un arbitre |
| Réduit surtout | la variance | le biais | selon les modèles |
| Exemple | Random Forest | Gradient Boosting, XGBoost | `StackingClassifier` |

## Bagging et Random Forest

1. Tirer $B$ échantillons **avec remise** dans les données (*bootstrap*), chacun de la taille du jeu.
2. Entraîner un arbre profond sur chacun.
3. Prédire par la moyenne (régression) ou le vote (classification).

Chaque tirage laisse de côté environ **37 %** des points, qui servent à évaluer l'arbre sans jeu de test (*out-of-bag*).
La **Random Forest** ajoute une règle : à chaque coupure, seul un sous-ensemble de variables tiré au hasard est examiné
(`max_features`). Les arbres se ressemblent moins, et leur moyenne en profite : [démonstration](#math-ml-ensembles).

## Boosting

**AdaBoost** augmente le poids des points mal classés avant d'entraîner le modèle suivant. **Gradient Boosting** entraîne
chaque arbre sur les erreurs restantes :

1. Partir d'une prédiction constante $F_0$ (la moyenne).
2. Calculer les résidus $r_i = y_i - F_{m-1}(x_i)$.
3. Entraîner un petit arbre $h_m$ à prédire ces résidus.
4. Ajouter une fraction de sa réponse : $F_m = F_{m-1} + \eta\, h_m$.
5. Recommencer $M$ fois, ou jusqu'à ce que l'erreur de validation remonte (*early stopping*).

### Exemple

Quatre points de valeurs $(1, 2, 6, 7)$, $\eta = 0{,}5$, des arbres à une seule coupure.

![Trois étapes de gradient boosting](../../diagrams/ml-boosting-steps.svg)

| Étape | Résidus | Réponse de l'arbre | Prédiction |
|---|---|---|---|
| 0 | | | 4 ; 4 ; 4 ; 4 |
| 1 | −3 ; −2 ; 2 ; 3 | −2,5 à gauche, +2,5 à droite | 2,75 ; 2,75 ; 5,25 ; 5,25 |
| 2 | −1,75 ; −0,75 ; 0,75 ; 1,75 | −1,25 à gauche, +1,25 à droite | 2,125 ; 2,125 ; 5,875 ; 5,875 |

> [!TIP]
> **XGBoost**, **LightGBM**, **CatBoost** et `HistGradientBoosting*` sont des versions rapides et régularisées, qui
> acceptent les valeurs manquantes : les choix forts sur données tabulaires.

> [!WARNING]
> Le boosting **overfit** si on ajoute trop d'arbres, et s'acharne sur les points aberrants. Le bagging, lui, ne se
> dégrade pas quand on ajoute des arbres.

> [!TIP]
> Les arbres coupent sur des seuils : pas besoin de mise à l'échelle.
