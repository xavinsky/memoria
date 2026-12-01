---
title: Construire un Autoencoder
subgroup: LLM
subsubgroup: Autoencoder
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Décodeur — upsampling avec Conv2DTranspose
Keras:
```
from keras.layers import Conv2DTranspose, Reshape
decoder = Sequential([
    layers.Dense(7*7*8, activation='tanh'),
    Reshape((7, 7, 8)),
    **Conv2DTranspose**(8, (2,2), strides=2, padding='same', activation='relu'),
    Conv2DTranspose(1, (2,2), strides=2, padding='same', activation='relu'),
])
```
PyTorch:
```
decoder = nn.Sequential(
    nn.Linear(2, 7 * 7 * 8), nn.Tanh(),
    nn.Unflatten(1, (8, 7, 7)),
    nn.**ConvTranspose2d**(8, 8, 2, stride=2), nn.ReLU(),
    nn.ConvTranspose2d(8, 1, 2, stride=2), nn.ReLU(),
)
```
Résultat: strides=2 double la taille spatiale à chaque couche (7→14→28) — inverse d'un MaxPooling2D, cf. page Modélisation ▸ Conv2DTranspose

## Assembler encodeur + décodeur
Keras:
```
from keras import Model
inputs = Input(shape=(28, 28, 1))
outputs = decoder(encoder(inputs))
autoencoder = **Model**(inputs, outputs)
```
PyTorch:
```
autoencoder = nn.**Sequential**(encoder, decoder)
```
Résultat: Functional API (cf. [Architectures non-linéaires](#syn-dl-functional-api)) — encoder et decoder restent utilisables séparément après coup

## Entraîner — la target est l'input
Keras:
```
autoencoder.compile(loss='mse', optimizer='adam')
autoencoder.fit(**X_train, X_train**, epochs=20)
```
PyTorch:
```
optimizer = torch.optim.Adam(autoencoder.parameters())
for xb in loader:
    optimizer.zero_grad()
    loss = nn.functional.mse_loss(autoencoder(xb), **xb**)
    loss.backward()
    optimizer.step()
```
Résultat: pas de label externe ; pour du débruitage : fit(X_train_noisy, X_train) — entrée bruitée, target propre

## Encoder seul — obtenir la représentation compressée
Keras: X_encoded = encoder.**predict**(X_train)
PyTorch:
```
autoencoder.eval()
with torch.inference_mode():
    X_encoded = **encoder**(X_train)
```
Résultat: ex: (60000, 28, 28, 1) → (60000, 2) — chaque image compressée en 2 valeurs
