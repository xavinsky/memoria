---
title: Couche récurrente — SimpleRNN, LSTM, GRU
subgroup: Modèles de base
subsubgroup: RNN
type: syntax
columns:
  Objectif: col-objectif
  Keras: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Ajouter une couche récurrente simple
Keras: model.add(layers.**SimpleRNN**(units=10, activation='tanh'))
PyTorch:
```
rnn = nn.**RNN**(input_size=n_features, hidden_size=10,
             batch_first=True)
```
Résultat: units = n_h (taille de l'état interne / nombre de "mémoires" parallèles) — cf. page Modélisation ▸ [Sous le capot d'une couche RNN](#dl-rnn-mechanics)

## Variantes plus robustes au vanishing gradient
Keras:
```
model.add(layers.**LSTM**(units=10))
model.add(layers.**GRU**(units=10))
```
PyTorch:
```
nn.**LSTM**(n_features, 10, batch_first=True)
nn.**GRU**(n_features, 10, batch_first=True)
```
Résultat: même syntaxe que SimpleRNN — cf. page Modélisation ▸ SimpleRNN, LSTM, GRU

## Préciser la forme d'entrée
Keras: model.add(Input(shape=(n_observations, n_features)))
PyTorch:
```
# entrée : (batch, n_observations, n_features)
sortie, h = rnn(torch.zeros(8, n_observations, n_features))
```
Résultat: shape = (longueur de séquence, nb de features par pas de temps) — **pas** de dimension batch
