---
title: Définir l'architecture — Sequential
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Créer un modèle séquentiel
Keras:
```
from keras import Sequential, layers
model = **Sequential**()
```
PyTorch:
```
from torch import nn
model = nn.**Sequential**()
```
Résultat: empile les couches ajoutées ensuite dans l'ordre — cf. page Modélisation ▸ [Neurone, Layer, Réseau](#dl-neuron-network)

## Ajouter une couche Dense (fully connected)
Keras: model.**add**(layers.Dense(10, activation='relu'))
PyTorch:
```
model.append(nn.**Linear**(4, 10))  # entrée 4, sortie 10
model.append(nn.**ReLU**())
```
Résultat: 10 neurones, activation ReLU — cf. page Modélisation ▸ [Fonctions d'activation](#dl-activation)

## Préciser la forme des inputs
Keras:
```
from keras import Input
model.add(**Input**(shape=(4,)))
```
PyTorch:
```
model = nn.Sequential(nn.**LazyLinear**(10))
# taille d'entrée déduite au 1er batch
```
Résultat: shape = tuple ; permet à Keras d'allouer le modèle immédiatement plutôt que d'inférer au 1er batch

## Dernière couche — régression (1 ou k valeurs)
Keras: model.add(layers.Dense(1, activation='**linear**'))
PyTorch:
```
nn.**Linear**(10, 1)  # sans activation
```
Résultat: 1 pour une seule valeur prédite, k pour un vecteur de k valeurs

## Dernière couche — classification binaire
Keras: model.add(layers.Dense(1, activation='**sigmoid**'))
PyTorch:
```
nn.**Linear**(10, 1)  # logit
proba = torch.**sigmoid**(model(X))
```
Résultat: 1 neurone, sortie interprétable comme une probabilité

## Dernière couche — classification multi-classe
Keras: model.add(layers.Dense(k, activation='**softmax**'))
PyTorch:
```
nn.**Linear**(10, k)  # k logits
proba = model(X).**softmax**(dim=1)
```
Résultat: k = nombre de classes, sortie = probabilités qui somment à 1

## Préparer la target pour du softmax (One-Hot)
Keras:
```
from keras.utils import to_categorical
y_cat = **to_categorical**(y)
```
PyTorch:
```
# inutile : CrossEntropyLoss attend des entiers
y_cat = nn.functional.**one_hot**(y, num_classes=k)
```
Résultat: transforme un vecteur d'entiers (0,1,2...) en matrice One-Hot (n, k) — nécessaire pour loss='categorical_crossentropy' ; alternative : garder y tel quel avec loss='sparse_categorical_crossentropy'

## Résumé du modèle (couches, nombre de params)
Keras: model.**summary**()
PyTorch:
```
print(model)
sum(p.**numel**() for p in model.parameters() if p.requires_grad)
```
Résultat: affiche chaque couche, sa output shape, son nombre de paramètres entraînables
