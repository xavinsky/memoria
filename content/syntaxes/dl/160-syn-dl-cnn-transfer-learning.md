---
title: Transfer Learning — charger & greffer un modèle pré-entraîné
subgroup: Modèles de base
subsubgroup: CNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Charger un modèle pré-entraîné sans sa tête
Keras:
```
from keras.applications.vgg16 import VGG16
base_model = **VGG16**(weights='imagenet', include_top=False, input_shape=(256, 256, 3))
```
PyTorch:
```
from torchvision import models
base = models.**vgg16**(
    weights=models.VGG16_Weights.DEFAULT).features
```
Résultat: include_top=False retire les couches Dense de classification d'origine (spécifiques à ImageNet) — ne garde que les couches de convolution

## Geler ses poids
Keras: base_model.**trainable** = False
PyTorch:
```
for p in base.parameters():
    p.**requires_grad** = False
```
Résultat: empêche ces couches d'être mises à jour pendant model.fit() — cf. page Modélisation ▸ Architecture typique &amp; Transfer Learning

## Greffer de nouvelles couches par-dessus
Keras:
```
model = Sequential([
    base_model,
    layers.Flatten(),
    layers.Dense(500, activation='relu'),
    layers.Dense(num_classes, activation='softmax'),
])
```
PyTorch:
```
model = nn.Sequential(base, nn.Flatten(),
                      nn.LazyLinear(500), nn.ReLU(),
                      nn.Linear(500, num_classes))
model(torch.zeros(1, 3, 224, 224))  # fixe LazyLinear
```
Résultat: un modèle pré-entraîné entier peut être passé comme premier élément de la forme liste de Sequential, exactement comme une couche normale

## Preprocessing spécifique au modèle pré-entraîné
Keras:
```
from keras.applications.vgg16 import preprocess_input
X_train_vgg = **preprocess_input**(X_train)
```
PyTorch:
```
tf = models.VGG16_Weights.DEFAULT.**transforms**()
X_vgg = tf(X_train)  # 224 × 224, stats ImageNet, valeurs 0-1
```
Résultat: chaque modèle pré-entraîné attend un preprocessing précis (ici : centrage RGB selon les stats ImageNet) — **pas** le /255 habituel ; alternative : l'insérer comme couche via layers.Lambda(preprocess_input) dans le Sequential

## Learning rate réduit pour le fine-tuning
Keras: model.compile(optimizer=optimizers.Adam(learning_rate=**1e-4**), loss='categorical_crossentropy')
PyTorch:
```
optimizer = torch.optim.Adam(
    (p for p in model.parameters() if p.requires_grad),
    lr=**1e-4**)
```
Résultat: plus faible que le défaut d'Adam (1e-3) — on ne veut ajuster les nouvelles couches qu'en douceur
