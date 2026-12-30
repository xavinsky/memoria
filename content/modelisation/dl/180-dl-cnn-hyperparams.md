---
title: Hyperparamètres de la convolution — strides, padding, pooling
subgroup: Modèles de base
subsubgroup: CNN
---

[[P:Conv2D]] · [[P:MaxPooling2D]]

![Max pooling](../../diagrams/dl-pooling.svg)

### La taille de sortie

Pour une entrée de côté $n$, un kernel de côté $k$, un padding $q$ et un stride $s$ :

```math
n_{sortie} = \Big\lfloor \frac{n + 2q - k}{s} \Big\rfloor + 1
```

$\lfloor \cdot \rfloor$ arrondit à l'entier inférieur.

| Couche appliquée à 28 × 28 | Calcul | Sortie |
|---|---|---|
| Conv 3 × 3, `valid` | $28 - 3 + 1$ | 26 × 26 |
| Conv 3 × 3, `same` ($q = 1$) | $28 + 2 - 3 + 1$ | 28 × 28 |
| Conv 3 × 3, `same`, stride 2 | $\lfloor 27/2 \rfloor + 1$ | 14 × 14 |
| MaxPooling 2 × 2 (après 26 × 26) | $\lfloor 24/2 \rfloor + 1$ | 13 × 13 |

:::compare
- **Strides — pas de déplacement du kernel** : strides=1 (défaut) : le kernel glisse d'1 pixel à la fois ; strides=2 : il saute un pixel sur deux → feature map deux fois plus petite en sortie
- **Padding — bords de l'image** : 'valid' (défaut) : pas de remplissage, la feature map **rétrécit** (le kernel ne peut pas dépasser les bords) ; 'same' : ajoute des pixels à 0 autour de l'image pour que la feature map garde **la même** taille que l'input
- **Pooling — après une convolution** : réduit la taille de la feature map sans aucun paramètre entraînable ; MaxPooling (le plus courant) garde le max de chaque sous-région, AveragePooling en fait la moyenne
:::

> [!TIP]
> Bonne pratique : une couche `MaxPooling2D` après chaque `Conv2D` — la feature map rétrécit progressivement pendant que le réseau s'enfonce dans les couches, jusqu'à la mise à plat avant les couches Dense : `Flatten`, ou **`GlobalAveragePooling2D`** (moyenne de chaque feature map), qui demande bien moins de paramètres et réduit l'overfitting.
