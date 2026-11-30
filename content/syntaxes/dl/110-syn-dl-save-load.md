---
title: Sauvegarder & charger un modèle
subgroup: Keras
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Sauvegarder un modèle entraîné
Keras:
```
from keras import models
models.**save_model**(model, 'my_model.keras')
```
PyTorch:
```
torch.**save**(model.state_dict(), "my_model.pt")
# les poids seuls : l'architecture reste dans le code
```
Résultat: format .keras (Keras 3) — indispensable pour partager/déployer un modèle sans le ré-entraîner

## Charger un modèle sauvegardé
Keras: loaded_model = models.**load_model**('my_model.keras')
PyTorch:
```
model = build_model()  # même architecture
model.**load_state_dict**(torch.load("my_model.pt", weights_only=True))
model.eval()
```
Résultat: renvoie un modèle directement utilisable avec .predict()/.evaluate()

## Sauvegarder/charger UNIQUEMENT les poids
Keras:
```
model.**save_weights**('weights.h5')
model.**load_weights**('weights.h5')
```
PyTorch:
```
# point de reprise : poids et optimizer
torch.save({"model": model.state_dict(),
            "optim": optimizer.state_dict()}, "ckpt.pt")
```
Résultat: fichier plus léger (pas l'architecture) — il faut redéfinir/reconstruire le même modèle avant de charger les poids dedans
