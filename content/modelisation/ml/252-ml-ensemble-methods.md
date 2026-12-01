---
title: Méthodes d'ensemble — bagging, boosting, stacking
subgroup: Modèles
subsubgroup: Arbres & ensembles
---

[[NP:RandomForestClassifier]] · [[NP:RandomForestRegressor]] · [[NP:BaggingClassifier]] · [[NP:AdaBoostClassifier]] · [[NP:GradientBoostingClassifier]] · [[NP:XGBRegressor]] · [[NP:VotingClassifier]] · [[NP:StackingClassifier]]

**Ensemble learning** = combiner plusieurs modèles de base (souvent des arbres de décision) pour obtenir une prédiction plus robuste qu'un seul modèle.

:::compare
- **Bagging (Bootstrap Aggregating) — parallèle** : entraîne plusieurs "weak learners" **en parallèle**, chacun sur un échantillon bootstrap (tirage aléatoire **avec** remise) du dataset, puis moyenne (régression) ou vote (classification) leurs prédictions. Réduit la **variance**. **Random Forest** = bagging d'arbres de décision.
- **Boosting — séquentiel** : entraîne les weak learners **en séquence**, chacun corrigeant les erreurs du précédent (plus de poids sur les observations mal prédites) ; les meilleurs weak learners pèsent plus dans le vote final. Réduit le **biais**.
- **Stacking** : entraîne des modèles **différents** (KNN, LogReg, arbre...) qui capturent chacun une structure différente des données, puis agrège leurs prédictions — par simple vote/moyenne (Voting) ou en entraînant un modèle final sur leurs prédictions (Stacking à proprement parler).
:::

**Bootstrapping** — les échantillons d'entraînement de chaque weak learner sont tirés aléatoirement **avec** remise dans le dataset d'origine. **Random Forest** ajoute le point clé : à **chaque coupure**, seul un sous-ensemble de features tiré au hasard est examiné (`max_features`), ce qui décorrèle les arbres.

> [!TIP]
> Le bagging s'applique à **n'importe quel** modèle (`BaggingClassifier`/`BaggingRegressor` avec n'importe quel estimator, pas seulement des arbres) — Random Forest n'est qu'un cas particulier optimisé pour les arbres.

**AdaBoost** — repondère les observations mal classées à chaque itération pour que le weak learner suivant s'y concentre davantage.

**Gradient Boosting** — au lieu de repondérer, chaque arbre apprend à prédire le **gradient négatif** de la loss pour l'ensemble déjà construit (avec la MSE : le résidu) ; la prédiction finale = prédiction initiale + somme des arbres, chacun pondéré par le **learning rate** η (*shrinkage*). Généralement plus performant qu'AdaBoost.

```math
D(x) = d_0 + \eta \, \big( d_{tree\,1}(x) + d_{tree\,2}(x) + ... + d_{tree\,n}(x) \big)
```

> [!TIP]
> **XGBoost** — implémentation dédiée et très optimisée du gradient boosting : approximation au second ordre de la loss, régularisation des feuilles, gestion native des valeurs manquantes, recherche des seuils par histogramme ; early stopping via un jeu de validation dédié.

> [!TIP]
> **Gradient boosting par histogrammes** : **LightGBM**, **CatBoost** et `HistGradientBoostingClassifier` / `Regressor` (scikit-learn) regroupent les valeurs en classes pour chercher les coupures, ce qui les rend rapides sur de gros volumes ; ils acceptent les valeurs manquantes (et, pour les trois, les variables catégorielles). Avec XGBoost, ce sont les choix forts sur données tabulaires.

:::compare
- **Avantages Bagging** : réduit la variance/overfitting, applicable à n'importe quel modèle
- **Inconvénients Bagging** : structure complexe, entraînement plus long, ignore la performance individuelle de chaque sous-modèle
- **Avantages Boosting** : les sous-modèles forts pèsent plus dans la décision finale, réduit le biais
- **Inconvénients Boosting** : arbres construits l'un après l'autre (seule la construction de chaque arbre se parallélise), overfit facilement, sensible aux outliers (temps passé à essayer de bien les prédire)
:::

> [!WARNING]
> Les modèles à base d'arbres (Random Forest, Gradient Boosting, XGBoost...) coupent sur des **seuils** (ordre, pas magnitude) — pas besoin de scaling, **sauf** si on les combine à une PCA en amont (qui a besoin de features scalées) ou dans une pipeline où on veut pouvoir switcher facilement entre modèles.
