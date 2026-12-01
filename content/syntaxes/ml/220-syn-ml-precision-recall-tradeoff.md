---
title: Precision-Recall Tradeoff
subgroup: Métriques
type: syntax
---

## Explorer tous les seuils
Syntaxe:
```
from sklearn.metrics import precision_recall_curve
precision, recall, thresholds = **precision_recall_curve**(y_val, y_proba_val)
```
Résultat: y_proba_val = model.predict_proba(X_val)[:,1] — precision et recall pour chaque seuil. Le seuil se choisit sur un jeu de **validation** (ou par CV), jamais sur le test : sinon le score annoncé est optimiste

## Trouver le seuil garantissant un recall minimum
Syntaxe:
```
scores = pd.DataFrame({'threshold':thresholds,'precision':precision[:-1],'recall':recall[:-1]})
scores[scores['recall'] >= 0.8].**tail**(1)
```
Résultat: parmi les seuils qui garantissent le recall visé, prendre le plus élevé donne en général la meilleure precision (elle n'est pas monotone en fonction du seuil : le vérifier)

## Appliquer le nouveau seuil pour reclasser
Syntaxe: preds = (model.predict_proba(X_test)[:,1] >= **seuil_choisi**).astype(int)  # au lieu de 0.5
Résultat: une fois le seuil optimal trouvé, reclasse les probabilités manuellement plutôt que d'utiliser model.predict() (seuil fixe à 0.5)

## Régler le seuil par validation croisée
Syntaxe:
```
from sklearn.model_selection import TunedThresholdClassifierCV
tuned = **TunedThresholdClassifierCV**(model, scoring='f1', cv=5)
tuned.fit(X_train, y_train)
tuned.best_threshold_, tuned.predict(X_test)
```
Résultat: sklearn 1.5 ou plus — choisit le seuil sur les plis d'entraînement, predict() l'applique ensuite. FixedThresholdClassifier(model, threshold=0.2) impose un seuil connu
