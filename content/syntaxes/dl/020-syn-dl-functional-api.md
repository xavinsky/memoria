---
title: Architectures non-linéaires — Functional API
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Définir les entrées
Keras:
```
from keras import Input
inputs = **Input**(shape=(10,))
```
PyTorch:
```
class Net(nn.**Module**):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 50)
        self.fc2 = nn.Linear(50, 1)
    def forward(self, x):
        x = torch.relu(self.fc1(x))
        return torch.sigmoid(self.fc2(x))
```
Résultat: point de départ obligatoire de la Functional API — pas de Sequential() ici

## Appeler les couches comme des fonctions
Keras:
```
x = layers.Dense(50, activation='relu')(inputs)
outputs = layers.Dense(1, activation='sigmoid')(x)
```
PyTorch:
```
# dans forward : des appels sur des tensors
x = torch.**relu**(nn.Linear(10, 50)(inputs))
outputs = torch.sigmoid(nn.Linear(50, 1)(x))
```
Résultat: chaque couche prend le tensor précédent en argument, au lieu d'un .add() séquentiel — permet de brancher plusieurs sorties sur un même tensor (architectures non-linéaires)

## Assembler le modèle
Keras:
```
from keras import Model
model = **Model**(inputs=inputs, outputs=outputs)
```
PyTorch:
```
model = **Net**()
# les couches créées dans __init__ sont
# les paramètres du modèle
```
Résultat: model se compile/entraîne ensuite exactement comme un Sequential (.compile(), .fit()...)

## Exposer la sortie de couches intermédiaires
Keras: sub_model = Model(inputs=model.inputs, outputs=[l.output for l in model.layers])
PyTorch:
```
sorties = {}
model.fc1.**register_forward_hook**(
    lambda m, i, o: sorties.update(fc1=o))
model(inputs)
```
Résultat: utile pour inspecter/visualiser ce qu'une couche a appris (ex: feature maps d'un CNN), sans ré-entraîner

## Modèle à plusieurs entrées — fusionner deux branches
Keras:
```
inputs_a = Input(shape=(60,))       # ex: branche texte
inputs_b = Input(shape=(18,))       # ex: branche tabulaire
...
combined = layers.**concatenate**([outputs_a, outputs_b])
x = layers.Dense(10, activation='relu')(combined)
outputs = layers.Dense(1, activation='linear')(x)
model = Model(inputs=[inputs_a, inputs_b], outputs=outputs)
```
PyTorch:
```
class DeuxBranches(nn.Module):
    def __init__(self):
        super().__init__()
        self.a = nn.Linear(60, 8)
        self.b = nn.Linear(18, 8)
        self.tete = nn.Linear(16, 1)
    def forward(self, xa, xb):
        h = torch.**cat**([torch.relu(self.a(xa)),
                       torch.relu(self.b(xb))], dim=1)
        return self.tete(h)
```
Résultat: chaque branche a son propre Input et sa propre suite de couches ; concatenate() les fusionne en un seul tensor juste avant la tête commune

## Entraîner un modèle à plusieurs entrées
Keras: model.fit(x=[X_a, X_b], y=y, validation_split=0.3, epochs=50)
PyTorch:
```
loader = DataLoader(TensorDataset(X_a, X_b, y),
                    batch_size=32, shuffle=True)
for xa, xb, yb in loader:
    optimizer.zero_grad()
    loss = loss_fn(model(**xa, xb**), yb)
    loss.backward()
    optimizer.step()
```
Résultat: x = **liste** d'arrays (un par Input, dans le même ordre que inputs=[...] à la création du modèle), pas un seul array

## Visualiser l'architecture (utile si multi-branches)
Keras: keras.utils.**plot_model**(model, "model.png", show_shapes=True)
PyTorch:
```
print(model)  # couches et dimensions
# pas de schéma intégré
```
Résultat: alternative à model.summary() — un schéma est souvent plus lisible qu'un texte pour un modèle à plusieurs entrées/branches
