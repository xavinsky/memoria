---
title: Autoencoder — encoder, décodeur, espace latent
subgroup: LLM
subsubgroup: Autoencoder
---

Un **Autoencoder** est un réseau à deux parties : un **encodeur** qui compresse l'input dans un espace de faible dimension (l'**espace latent**, ou bottleneck), et un **décodeur** qui tente de **reconstruire** l'input original à partir de cette représentation compressée.

![Le goulot central force la compression.](../../diagrams/nn-autoencodeur.svg)

Le goulot central force la compression. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

```math
X \xrightarrow{\text{Encoder}} z\ (\text{latent},\ \dim(z) \ll \dim(X)) \xrightarrow{\text{Decoder}} \hat X
```

Entraînement **non** supervisé dans sa forme : pas de label externe — la target **est** l'input lui-même ($y = X$). La loss compare $X$ à sa reconstruction $\hat X$ (MSE, comparaison pixel par pixel pour des images).

> [!TIP]
> Contrairement à une [PCA](#ml-pca), qui trouve la meilleure combinaison **linéaire** des features, un Autoencoder peut apprendre une compression NON-LINÉAIRE — plus flexible, mais sans les garanties mathématiques de la PCA (composantes non orthogonales, pas de % de variance expliquée directement lisible).
