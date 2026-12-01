---
title: Stratégies multiclasse (One-vs-Rest vs One-vs-One)
subgroup: Modèles
subsubgroup: Modèles linéaires
---

[[NP:OneVsRestClassifier]] · [[NP:OneVsOneClassifier]]

Certains classifieurs sont nativement **binaires** (2 classes seulement). Pour les étendre à un problème à k classes, deux stratégies génériques combinent plusieurs classifieurs binaires — utilisables avec n'importe quel modèle de base.

:::compare
- **One-vs-Rest (OvR / One-vs-All)** : entraîne k modèles, chacun "cette classe" vs "toutes les autres" combinées — à la prédiction, la classe de plus forte probabilité l'emporte. Moins coûteux (k modèles), mais dilue les différences propres à chaque paire de classes
- **One-vs-One (OvO)** : entraîne un modèle par **paire** de classes (k(k-1)/2 modèles) — à la prédiction, vote majoritaire entre tous les sous-modèles. Capture mieux les différences spécifiques à chaque paire, mais le nombre de modèles explose avec k
:::

> [!TIP]
> Beaucoup de modèles Sklearn gèrent le multiclasse sans rien ajouter, chacun à sa façon : `LogisticRegression` est **multinomiale** (softmax, un seul modèle) avec le solveur par défaut `lbfgs` ; `SVC` entraîne en interne en **OvO** (`decision_function_shape='ovr'` ne change que la forme des scores renvoyés). `OneVsRestClassifier`/`OneVsOneClassifier` servent à **forcer** une stratégie, ou à l'appliquer à un modèle purement binaire.
