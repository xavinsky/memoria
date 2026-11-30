---
title: Data Augmentation — couches Keras
subgroup: Modèles de base
subsubgroup: CNN
type: syntax
---

## Définir les transformations
Incorrect: from keras.preprocessing.image import ImageDataGenerator
Syntaxe:
```
augmentation = keras.Sequential([
    layers.**RandomFlip**('horizontal'),
    layers.**RandomRotation**(0.1),
    layers.**RandomTranslation**(0.1, 0.1),
    layers.**RandomZoom**(0.1),
])
```
Résultat: chaque couche active un type de variation aléatoire (ImageDataGenerator n'est plus importable depuis keras)

## Intégrer au modèle
Syntaxe:
```
model = keras.Sequential([
    keras.Input(shape=(32, 32, 3)),
    **augmentation**,
    layers.Rescaling(1./255),
    # ... convolutions, sortie
])
```
Résultat: actives UNIQUEMENT pendant model.fit() (comme Dropout), inactives à la validation et à l'inférence — pas de logique séparée à maintenir

## Entraîner
Syntaxe: model.**fit**(X_train, y_train, validation_data=(X_val, y_val), epochs=50)
Résultat: cf. page Modélisation ▸ [Data Augmentation](#dl-cnn-data-augmentation) ; les images de validation ne sont pas augmentées

## Visualiser des images augmentées
Syntaxe: augmentation(images, **training=True**)
Résultat: sans training=True, les couches renvoient les images inchangées
