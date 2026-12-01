---
title: Séquences de longueurs différentes — padding & Masking
subgroup: Modèles de base
subsubgroup: RNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Uniformiser la longueur des séquences
Keras:
```
import keras
X_pad = keras.utils.**pad_sequences**(X, dtype='float32', padding='post', value=-1000)
```
PyTorch:
```
from torch.nn.utils.rnn import pad_sequence
X_pad = **pad_sequence**(sequences, batch_first=True,
                     padding_value=0.0)
```
Résultat: padding='post' = ajoute le padding à **la fin** (requis par cuDNN avec Masking) ; value = valeur absente des vraies données

## Ignorer le padding pendant l'entraînement
Keras: model.add(layers.**Masking**(mask_value=-1000))
PyTorch:
```
from torch.nn.utils.rnn import pack_padded_sequence
packed = **pack_padded_sequence**(X_pad, longueurs,
    batch_first=True, enforce_sorted=False)
sortie, h = rnn(packed)  # le padding est ignoré
```
Résultat: 1ère couche du modèle — même valeur que celle utilisée dans pad_sequences
