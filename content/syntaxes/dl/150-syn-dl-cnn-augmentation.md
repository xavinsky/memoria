---
title: Data Augmentation — couches Keras
subgroup: Modèles de base
subsubgroup: CNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Définir les transformations
Incorrect: from keras.preprocessing.image import ImageDataGenerator
Keras:
```
augmentation = keras.Sequential([
    layers.**RandomFlip**('horizontal'),
    layers.**RandomRotation**(0.1),
    layers.**RandomTranslation**(0.1, 0.1),
    layers.**RandomZoom**(0.1),
])
```
PyTorch:
```
from torchvision.transforms import v2
augmentation = v2.Compose([
    v2.**RandomHorizontalFlip**(),
    v2.**RandomAffine**(degrees=36, translate=(0.1, 0.1),
                    scale=(0.9, 1.1)),
])
```
Résultat: chaque couche active un type de variation aléatoire (ImageDataGenerator n'est plus importable depuis keras)

## Intégrer au modèle
Keras:
```
model = keras.Sequential([
    keras.Input(shape=(32, 32, 3)),
    **augmentation**,
    layers.Rescaling(1./255),
    # ... convolutions, sortie
])
```
PyTorch:
```
# dans le Dataset du train seulement
train_tf = v2.Compose([augmentation,
                       v2.ToDtype(torch.float32, scale=True)])
```
Résultat: actives **uniquement** pendant model.fit() (comme Dropout), inactives à la validation et à l'inférence — pas de logique séparée à maintenir

## Entraîner
Keras: model.**fit**(X_train, y_train, validation_data=(X_val, y_val), epochs=50)
PyTorch:
```
# image par image : sur un batch, v2 tire les mêmes
# paramètres pour toutes les images
for xb, yb in loader:
    xb = torch.**stack**([augmentation(img) for img in xb])
    # puis l'étape d'entraînement habituelle
```
Résultat: cf. page Modélisation ▸ [Data Augmentation](#dl-cnn-data-augmentation) ; les images de validation ne sont pas augmentées

## Visualiser des images augmentées
Keras: augmentation(images, **training=True**)
PyTorch:
```
images_aug = **augmentation**(image)
# toujours actif : pas de mode entraînement
```
Résultat: sans training=True, les couches renvoient les images inchangées
