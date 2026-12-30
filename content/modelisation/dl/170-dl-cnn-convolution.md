---
title: Convolution — kernel, filtre, feature map
subgroup: Modèles de base
subsubgroup: CNN
---

[[P:Conv2D]]

![Chaque neurone de convolution ne voit qu'une partie de l'entrée.](../../diagrams/nn-cnn.svg)

Chaque neurone de convolution ne voit qu'une partie de l'entrée. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

Une **convolution** fait glisser un petit **kernel** (ex: 3×3) sur l'image : à chaque position, elle multiplie terme à terme (≠ produit matriciel) le kernel et la portion d'image qu'il recouvre, puis somme le résultat — ce qui produit une valeur en sortie par position.

![Une convolution sur un bord](../../diagrams/dl-convolution.svg)

```math
S_{i,j} = \sum_{a=0}^{k-1}\sum_{b=0}^{k-1} I_{i+a,\, j+b}\; K_{a,b} + biais
```

$I$ est l'image, $K$ le kernel de côté $k$, $S$ la *feature map*.

1. Multiplication élément par élément entre le kernel et la sous-partie de l'image qu'il recouvre
2. Somme des produits → une valeur de sortie pour cette position
3. Le kernel glisse (convolue) sur toutes les positions possibles de l'image → une **feature map** en sortie

Les valeurs du kernel ne sont pas choisies à la main : comme les poids d'un neurone Dense, elles sont initialisées aléatoirement puis **apprises** pendant `model.fit()` (forward/backward propagation, cf. [Forward & Backward Propagation](#dl-backpropagation)) — seule l'opération change (convolution au lieu de régression linéaire).

Pour une image à plusieurs channels, un **filtre** regroupe un kernel **par** channel — leurs sorties sont sommées (+ un biais) pour ne produire qu'**une** seule feature map par filtre. Une couche de convolution applique plusieurs filtres en parallèle, exactement comme un layer Dense applique plusieurs neurones en parallèle sur le même input.

```math
n_{param}(\text{1 filtre}) = (\text{channels} \times k_h \times k_w) + 1_{biais}
```

Ex: 1 filtre de kernels (3,3) sur une image à 3 channels → $3 \times (3\times3) + 1 = 28$ paramètres — indépendant de la taille de l'image (contrairement à un Dense), ce qui règle le problème #1 ci-dessus.
