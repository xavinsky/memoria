---
title: Early Stopping (callback)
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Créer le callback
Keras:
```
from keras.callbacks import EarlyStopping
es = **EarlyStopping**(patience=20, restore_best_weights=True)
```
PyTorch:
```
# pas de callback intégré : état à tenir
import copy
patience, wait, best = 20, 0, float("inf")
best_state = copy.**deepcopy**(model.state_dict())
```
Résultat: patience = nb d'epochs tolérées sans amélioration de la loss de validation avant d'arrêter — cf. page Modélisation ▸ [Early Stopping & jeu de validation](#dl-early-stopping)

## Fournir un jeu de validation explicite
Keras: model.fit(X_train, y_train, validation_data=(X_val, y_val), callbacks=[es])
PyTorch:
```
n = int(0.7 * len(X))  # 30 % de fin en validation
X_tr, X_val = X[:n], X[n:]
y_tr, y_val = y[:n], y[n:]
```
Résultat: alternative : validation_split=0.3 (prend les 30% **derniers** indices du train, **avant** le shuffle — pas de fuite de données)

## Entraîner avec beaucoup d'epochs
Keras: model.**fit**(X_train, y_train, epochs=1000, callbacks=[es])
PyTorch:
```
for epoch in range(1000):
    train_one_epoch()
    val = evaluate(X_val, y_val)
    if val < best:
        best, wait = val, 0
        best_state = copy.deepcopy(model.state_dict())
    else:
        wait += 1
    if wait >= patience:
        break
model.**load_state_dict**(best_state)
```
Résultat: epochs volontairement élevé : c'est l'EarlyStopping qui arrête réellement l'entraînement, pas ce nombre

## Surveiller une autre métrique que la loss
Keras: es = EarlyStopping(**monitor**='val_accuracy', patience=5, restore_best_weights=True)
PyTorch:
```
# surveiller l'accuracy : plus grand = mieux
with torch.inference_mode():
    acc = (model(X_val).argmax(1) == y_val).float().**mean**().item()
```
Résultat: monitor='val_loss' par défaut — utile quand l'accuracy (ou une autre métrique) est plus pertinente que la loss pour juger de l'arrêt
