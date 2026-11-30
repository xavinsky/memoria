---
title: Pooling — réduire la taille sans paramètres
subgroup: Modèles de base
subsubgroup: CNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Max-pooling (garde le max de chaque zone)
Keras: model.add(layers.**MaxPool2D**(pool_size=(2, 2)))
PyTorch:
```
nn.**MaxPool2d**(2)
```
Résultat: bonne pratique : une couche MaxPool2D après chaque Conv2D — cf. page Modélisation ▸ Hyperparamètres de la convolution

## Average-pooling (moyenne de chaque zone)
Keras: model.add(layers.**AveragePooling2D**(pool_size=(2, 2)))
PyTorch:
```
nn.**AvgPool2d**(2)
```
Résultat: moins courant que MaxPooling en pratique
