---
title: Compiler & entraîner
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Compiler une régression (loss + optimizer)
Keras: model.**compile**(loss='mse', optimizer='adam', metrics=['mae'])
PyTorch:
```
loss_fn = nn.**MSELoss**()
optimizer = torch.optim.Adam(model.parameters())
```
Résultat: metrics est affiché à chaque epoch ; l'accuracy n'a pas de sens sur une cible continue — cf. page Modélisation ▸ Entraînement

## Compiler une classification binaire
Keras: model.**compile**(loss='binary_crossentropy', optimizer='adam', metrics=['accuracy'])
PyTorch:
```
loss_fn = nn.**BCEWithLogitsLoss**()
# attend des logits et des cibles float
```
Résultat: dernière couche Dense(1, activation='sigmoid')

## Compiler — régression sur target positive étalée
Keras: model.compile(loss='**msle**', optimizer='adam')
PyTorch:
```
# pas de loss intégrée
loss = nn.functional.mse_loss(torch.**log1p**(pred), torch.log1p(y))
```
Résultat: Mean Squared Log Error — cf. page Modélisation ▸ [Loss Functions](#ml-loss-functions) ; dernière couche 'relu', pas 'linear'

## Personnaliser l'optimizer (learning rate...)
Keras:
```
from keras.optimizers import Adam, SGD
model.compile(optimizer=**Adam**(learning_rate=0.01), loss='mse')
```
PyTorch:
```
optimizer = torch.optim.**Adam**(model.parameters(), lr=0.01)
```
Résultat: instancier l'optimizer plutôt qu'un string ('adam') permet de régler learning_rate et les autres hyperparamètres — cf. page Modélisation ▸ Choisir un optimizer

## Learning rate qui décroît automatiquement (scheduler)
Keras:
```
from keras.optimizers.schedules import ExponentialDecay
lr_schedule = **ExponentialDecay**(initial_learning_rate=0.001, decay_steps=200, decay_rate=0.5)
model.compile(optimizer=Adam(learning_rate=lr_schedule), loss='mse')
```
PyTorch:
```
scheduler = torch.optim.lr_scheduler.**ExponentialLR**(
    optimizer, gamma=0.5 ** (1 / 200))
# scheduler.step() après chaque batch
```
Résultat: decay_steps = nb d'iterations (mises à jour, pas epochs) avant chaque décroissance ; decay_rate = facteur multiplicatif appliqué ; partir d'un taux proche du défaut d'Adam (0.001), 100 fois plus fait souvent échouer l'entraînement

## Compiler quand la dernière couche n'a pas de softmax
Keras:
```
loss = keras.losses.SparseCategoricalCrossentropy(**from_logits**=True)
model.compile(optimizer='adam', loss=loss)
```
PyTorch:
```
loss_fn = nn.**CrossEntropyLoss**()
# attend toujours des logits
```
Résultat: si la couche de sortie renvoie des logits bruts (pas d'activation), la loss doit le savoir (from_logits=True) pour appliquer elle-même le softmax en interne — sinon elle traite des logits comme des probabilités déjà normalisées et la loss est **faussée** dès le départ

## Entraîner
Keras: model.**fit**(X_train, y_train, batch_size=32, epochs=10)
PyTorch:
```
from torch.utils.data import DataLoader, TensorDataset
loader = **DataLoader**(TensorDataset(X_train, y_train),
                    batch_size=32, shuffle=True)
for epoch in range(10):
    model.train()
    for xb, yb in loader:
        optimizer.**zero_grad**()
        loss = loss_fn(model(xb), yb)
        loss.**backward**()
        optimizer.**step**()
```
Résultat: batch_size = taille des sous-ensembles utilisés à chaque update ; epochs = nb de passages complets sur le dataset

## Évaluer sur le test set
Keras: model.**evaluate**(X_test, y_test)
PyTorch:
```
model.**eval**()
with torch.**inference_mode**():
    test_loss = loss_fn(model(X_test), y_test).item()
```
Résultat: renvoie [loss, metrics] — équivalent de .score() côté Sklearn

## Prédire
Keras: model.**predict**(X_new)
PyTorch:
```
model.eval()
with torch.**inference_mode**():
    y_pred = model(X_new)
```
Résultat: tableau de sorties (probabilités si sigmoid/softmax en dernière couche)
