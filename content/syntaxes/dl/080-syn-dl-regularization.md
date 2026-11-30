---
title: Régularisation — L1/L2 & Dropout
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Régulariser les poids d'une couche (L1/L2)
Keras:
```
from keras import regularizers
reg = regularizers.**L2**(0.01)
layers.Dense(50, activation='relu', kernel_regularizer=reg)
```
PyTorch:
```
# terme ajouté à la loss dans la boucle
loss = loss_fn(model(xb), yb)
loss = loss + 0.01 * (couche.weight ** 2).**sum**()
# proche mais différent : AdamW(weight_decay=...)
```
Résultat: kernel_regularizer = poids W, le choix par défaut ; regularizers.L1(...) / regularizers.l1_l2(l1=..., l2=...) existent aussi

## Régulariser les biais / la sortie d'une couche
Keras:
```
layers.Dense(20, activation='relu', bias_regularizer=reg)
layers.Dense(10, activation='relu', activity_regularizer=reg)
```
PyTorch:
```
loss = loss + 0.01 * (couche.bias ** 2).sum()
h = couche(xb)  # pénalité sur la sortie
loss = loss + 0.01 * (h ** 2).**sum**() / len(xb)
```
Résultat: bias_regularizer = biais b (rare) ; activity_regularizer = sortie f(W·X+b) (sparsité, ex: autoencoders)

## Ajouter du Dropout
Keras: model.add(layers.**Dropout**(rate=0.2))
PyTorch:
```
nn.**Dropout**(p=0.2)
# actif après model.train(), inactif après model.eval()
```
Résultat: rate = fraction de neurones "tués" à chaque itération d'entraînement — actif seulement pendant model.fit()
