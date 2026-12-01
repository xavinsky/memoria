---
title: Sortie complète & stacking — return_sequences
subgroup: Modèles de base
subsubgroup: RNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Ne garder que le dernier état (défaut)
Keras: layers.SimpleRNN(10)
PyTorch:
```
sortie, _ = rnn(x)
dernier = sortie[**:, -1**]  # (batch, units)
```
Résultat: sortie = (batch, units) — 1 vecteur par séquence

## Garder la sortie à chaque pas de temps
Keras: layers.SimpleRNN(10, **return_sequences**=True)
PyTorch:
```
sortie, _ = **rnn**(x)  # (batch, n_observations, units)
```
Résultat: sortie = (batch, n_observations, units) — nécessaire pour prédire une séquence ou empiler un autre RNN

## Empiler deux couches récurrentes
Keras:
```
model.add(layers.SimpleRNN(10, return_sequences=True))
model.add(layers.SimpleRNN(3))
```
PyTorch:
```
rnn1 = nn.RNN(1, 10, batch_first=True)
rnn2 = nn.RNN(10, 3, batch_first=True)
sortie, _ = rnn1(x)
sortie, _ = **rnn2**(sortie)
dernier = sortie[:, -1]
```
Résultat: return_sequences=True sur **toutes** les couches sauf la dernière — cf. page Modélisation ▸ Sortie d'une couche RNN
