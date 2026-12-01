---
title: Historique d'entraînement — History
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Récupérer l'historique d'entraînement
Keras: history = model.**fit**(X_train, y_train, epochs=100)
PyTorch:
```
history = {"loss": []}
# à chaque epoch de la boucle :
history["loss"].**append**(train_one_epoch())
```
Résultat: le retour de .fit() est un objet History — history.history est un dict {"loss": [...], "accuracy": [...]}, une valeur par epoch

## Tracer la courbe de loss
Keras: plt.plot(history.history['**loss**'])
PyTorch:
```
plt.plot(history["**loss**"])
```
Résultat: clé toujours présente, quelle que soit la tâche

## Comparer train vs validation
Keras:
```
model.fit(X_train, y_train, **validation_data**=(X_val, y_val), epochs=100)
plt.plot(history.history['loss']); plt.plot(history.history['**val_loss**'])
```
PyTorch:
```
history["val_loss"] = []
# à chaque epoch, en mode eval :
history["val_loss"].append(evaluate(X_val, y_val))
plt.plot(history["**val_loss**"])
```
Résultat: les clés val_* n'existent **que** si validation_data (ou validation_split) est passé à .fit() — mêmes clés pour une métrique : val_accuracy, etc.
