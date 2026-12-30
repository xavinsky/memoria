---
title: Conv2DTranspose — l'inverse d'une convolution
subgroup: LLM
subsubgroup: Autoencoder
---

[[P:Conv2DTranspose]]

Un décodeur d'images doit faire l'inverse d'un CNN classique : partir d'un vecteur compressé et **agrandir** progressivement l'image jusqu'à retrouver sa taille d'origine, plutôt que la réduire (Conv2D + MaxPooling, cf. [Convolution](#dl-cnn-convolution)).

**Conv2DTranspose** fait cela : avec `strides > 1`, elle **double** (ou plus) la taille spatiale à chaque couche, au lieu de la réduire.

![Le noyau tamponné](../../diagrams/dl-conv-transpose.svg)

Chaque valeur d'entrée « tamponne » le kernel sur la sortie, pondéré par cette valeur ; les tampons qui se recouvrent
s'additionnent. Avec `padding='same'`, la taille est multipliée par le stride :

```
entrée 1 × 2 :  [a b]          kernel : [1 1]        stride 2
sortie 1 × 4 :  [a a b b]
```

> [!TIP]
> Architecture typique d'un décodeur : une couche Dense "déplie" le vecteur latent vers une petite grille (ex: 7×7×8), un `Reshape` lui redonne une forme d'image, puis plusieurs `Conv2DTranspose` (strides=2) doublent la taille à chaque couche jusqu'à retrouver les dimensions de l'image d'origine (7→14→28).
