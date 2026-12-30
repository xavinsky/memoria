---
title: Neurone, Layer, Réseau de neurones
subgroup: Fondamentaux
notations: true
---

Un **neurone** fait deux choses : une somme pondérée de ses entrées, comme une
[régression linéaire](#ml-linear-regression), puis une fonction d'**activation** non linéaire.

![Un neurone](../../diagrams/dl-neuron.svg)

```math
sortie = f\Big(\sum_{k=1}^{n} w_k x_k + b\Big)
```

$x_k$ sont les entrées, $w_k$ les **poids** (l'importance de chaque entrée), $b$ le **biais** (la constante), $f$
l'[activation](#dl-activation).

**Exemple** : avec $x = (2 ; 3)$, $w = (0{,}5 ; -1)$, $b = 1$ et l'activation ReLU, la somme vaut
$0{,}5 \times 2 - 1 \times 3 + 1 = -1$ et la sortie $\max(0, -1) = 0$.

### Des neurones au réseau

![Quelques neurones par couche.](../../diagrams/nn-dense.svg)

Quelques neurones par couche. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

- Une **couche** : des neurones en parallèle, qui reçoivent les mêmes entrées avec chacun ses poids.
- Un **réseau** : des couches empilées, la sortie de l'une servant d'entrée à la suivante.
- Le **Deep Learning** : un réseau à beaucoup de couches.

Une couche s'écrit d'un bloc, avec une matrice de poids $W$ :

```math
h = f(Wx + b)
\qquad\qquad
\hat y = f_\theta(x)
```

$\theta$ réunit tous les poids et biais. Une couche dense de $m$ neurones à $n$ entrées a $m \times n + m$ paramètres :
100 entrées et 32 neurones en font 3232.

### Ce que les couches apportent : le XOR

Sortie voulue : 1 si **une seule** des deux entrées vaut 1. Aucune droite ne sépare ces cas, donc aucun neurone seul n'y
arrive. Deux neurones cachés suffisent :

```math
h_1 = ReLU(x_1 + x_2) \qquad h_2 = ReLU(x_1 + x_2 - 1) \qquad \hat y = h_1 - 2 h_2
```

| $x_1, x_2$ | $h_1$ | $h_2$ | $\hat y$ |
|---|---|---|---|
| 0, 0 | 0 | 0 | 0 |
| 1, 0 ou 0, 1 | 1 | 0 | 1 |
| 1, 1 | 2 | 1 | 0 |
