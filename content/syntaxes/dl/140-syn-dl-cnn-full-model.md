---
title: 'Modèle CNN complet (ex: MNIST)'
subgroup: Modèles de base
subsubgroup: CNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Architecture — convolutions + pooling puis Dense
Keras:
```
model = Sequential([
    Input(shape=(28, 28, 1)),
    layers.**Rescaling**(scale=1./255.),
    layers.Conv2D(16, (3, 3), padding='same', activation='relu'),
    layers.MaxPool2D(pool_size=(2, 2)),
    layers.Conv2D(32, (2, 2), padding='same', activation='relu'),
    layers.MaxPool2D(pool_size=(2, 2)),
    layers.**Flatten**(),
    layers.Dense(50, activation='relu'),
    layers.Dropout(0.3),
    layers.Dense(10, activation='softmax'),
])
```
PyTorch:
```
model = nn.Sequential(          # entrées (n, 1, 28, 28) / 255
    nn.Conv2d(1, 16, 3, padding="same"), nn.ReLU(),
    nn.MaxPool2d(2),
    nn.Conv2d(16, 32, 2, padding="same"), nn.ReLU(),
    nn.MaxPool2d(2),
    nn.**Flatten**(),
    nn.Linear(32 * 7 * 7, 50), nn.ReLU(),
    nn.Dropout(0.3),
    nn.Linear(50, 10),          # 10 logits
)
```
Résultat: Rescaling intégré au modèle (cf. [Preprocessing intégré au modèle](#syn-dl-preprocessing)) ; Flatten uniquement à la **fin**, juste avant les couches Dense ; kernel_size decroît / filtres augmentent en profondeur — cf. page Modélisation ▸ [Architecture typique & Transfer Learning](#dl-cnn-transfer-learning)

## Compiler sans One-Hot Encoder la target
Keras: model.compile(loss='**sparse_categorical_crossentropy**', optimizer='adam', metrics=['accuracy'])
PyTorch:
```
loss_fn = nn.**CrossEntropyLoss**()  # labels entiers
optimizer = torch.optim.Adam(model.parameters())
```
Résultat: équivalent de categorical_crossentropy + to_categorical(y), mais prend directement des labels entiers (0,1,2...) en target
