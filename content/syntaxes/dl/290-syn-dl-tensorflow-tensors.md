---
title: Manipuler des tensors (équivalents Numpy)
subgroup: TensorFlow
type: syntax
columns:
  Objectif: col-objectif
  TensorFlow: col-syntaxe
  PyTorch: col-syntaxe
  Résultat: col-resultat
---

## Créer un tensor constant
TensorFlow:
```
import tensorflow as tf
tf.**constant**([1, 2, 3])  # ou tf.ones((3,3)), tf.zeros((3,3))
```
PyTorch:
```
import torch
torch.**tensor**([1, 2, 3])  # torch.ones((3, 3)), torch.zeros((3, 3))
```
Résultat: un tf.Tensor — équivalent de np.array()/np.ones()/np.zeros(), **pas** un ndarray

## Reconvertir un tensor en tableau Numpy
TensorFlow: x.**numpy**()
PyTorch:
```
x.**numpy**()  # sur GPU : x.cpu().numpy()
# avec gradient : x.detach().numpy()
```
Résultat: ndarray — pour inspecter/afficher un résultat **en dehors** du graphe, jamais dans une loss/metric/layer custom (cf. [Pourquoi tf.* et pas Numpy/Pandas](#dl-tf-ops-required))

## Élever au carré
TensorFlow: **tf**.square(x)
PyTorch:
```
torch.**square**(x)
```
Résultat: équivalent de np.square(x) / x**2

## Valeur absolue
TensorFlow: **tf**.abs(x)
PyTorch:
```
torch.**abs**(x)
```
Résultat: équivalent de np.abs(x)

## Racine carrée
TensorFlow: **tf**.sqrt(x)
PyTorch:
```
torch.**sqrt**(x)
```
Résultat: équivalent de np.sqrt(x)

## Moyenne (réduit le tensor à un scalaire)
TensorFlow: **tf**.reduce_mean(x)
PyTorch:
```
torch.**mean**(x)  # entiers : x.float() d'abord
```
Résultat: équivalent de np.mean(x) — 'reduce' = agrège en réduisant une dimension du tensor

## Somme (réduit le tensor à un scalaire)
TensorFlow: **tf**.reduce_sum(x)
PyTorch:
```
torch.**sum**(x)
```
Résultat: équivalent de np.sum(x)

## Convertir un array/une liste en tensor
TensorFlow: tf.**convert_to_tensor**(array)  # ou tf.constant(liste)
PyTorch:
```
torch.**as_tensor**(array)
```
Résultat: équivalent de np.array() — convert_to_tensor pour un array Numpy, constant pour une liste Python

## Changer le dtype
TensorFlow: tf.**cast**(tensor, dtype=tf.float32)
PyTorch:
```
tensor.**to**(torch.float32)
```
Résultat: équivalent de .astype() côté Numpy/Pandas

## Ajouter/reformer les dimensions
TensorFlow:
```
tf.**expand_dims**(x, axis=0)   # équivalent de np.expand_dims
tf.**reshape**(x, (1, 3, 3))     # équivalent de x.reshape(...)
```
PyTorch:
```
torch.**unsqueeze**(x, 0)
x.**reshape**(1, 3, 3)
```
Résultat: mêmes usages qu'en Numpy — utile pour ajouter la dimension batch/canal attendue par une couche

## Produit matriciel
TensorFlow: tf.**matmul**(a, b, transpose_b=True)
PyTorch:
```
a **@** b.T
```
Résultat: équivalent de a @ b / np.matmul — transpose_a/transpose_b évitent un .T explicite avant l'appel

## Empiler / répéter des tensors
TensorFlow:
```
tf.**concat**([t1, t2], axis=0)   # équivalent de np.concatenate
tf.**tile**(t, [50, 1])            # répète t 50 fois sur l'axe 0
```
PyTorch:
```
torch.**cat**([t1, t2], dim=0)
t.**repeat**(50, 1)
```
Résultat: concat assemble des tensors déjà existants ; tile répète **un seul** tensor plusieurs fois
