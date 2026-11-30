---
title: Preprocessing intégré au modèle — Normalization
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Scaler en dehors du modèle (façon Sklearn)
Keras:
```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train)
X_train_scaled = scaler.transform(X_train)
```
PyTorch:
```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler().fit(X_train)
X_train_scaled = scaler.transform(X_train)
```
Résultat: fonctionne, mais il faut refaire cette étape à chaque prédiction — le scaler vit en dehors du modèle sauvegardé

## Intégrer le scaling dans l'architecture
Keras:
```
from keras.layers import Normalization
norm = **Normalization**()
norm.adapt(X_train)
model.add(norm)
```
PyTorch:
```
class Normalisation(nn.Module):
    def __init__(self, X):
        super().__init__()
        self.**register_buffer**("moy", X.mean(0))
        self.register_buffer("ect", X.std(0, correction=0))
    def forward(self, x):
        return (x - self.moy) / self.ect

model = nn.Sequential(Normalisation(X_train), nn.Linear(4, 1))
```
Résultat: norm.adapt() calcule moyenne/écart-type sur X_train (équivalent d'un .fit()) ; ajoutée comme 1ère couche, elle scale automatiquement toute entrée du modèle (train, test, futures prédictions)

## Autres couches de preprocessing intégrables
Keras: CategoryEncoding (OneHotEncoder), TextVectorization (NLP), Resizing (images)...
PyTorch:
```
# pas de couches équivalentes dans torch.nn :
# torchvision.transforms (images),
# tokenizer Hugging Face (texte)
```
Résultat: même logique que Normalization : le preprocessing fait partie du modèle sauvegardé, plus besoin de le répéter manuellement à l'inférence
