---
title: VAE — autoencodeur variationnel
subgroup: LLM
subsubgroup: Autoencoder
notations: true
---

Un [autoencodeur](#dl-autoencoder) dont l'encodeur produit non pas un point mais une **loi** (moyenne $\mu$, écart-type $\sigma$) dans l'espace latent. L'espace devient continu : on peut y tirer un point et le décoder pour **générer**.

![L'encodeur produit une loi, dans laquelle on tire z.](../../diagrams/nn-vae.svg)

L'encodeur produit une loi, dans laquelle on tire z. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

La loss additionne la **reconstruction** et un terme [KL](#proba-entropie-kl) qui rapproche chaque loi latente de la loi normale centrée réduite.

```math
L = L_{reconstruction} + \frac{1}{2} \sum_j \left( \mu_j^2 + \sigma_j^2 - 1 - \log \sigma_j^2 \right)
```

Le second terme est la divergence [KL](#proba-entropie-kl) entre la loi encodée et la loi normale :
[démonstration](#math-dl-vae).

### L'entraînement

1. Encoder $x$ en une moyenne $\mu$ et un écart-type $\sigma$.
2. Tirer $\varepsilon$ au hasard et former $z = \mu + \sigma \odot \varepsilon$.
3. Décoder $z$ en $\hat x$.
4. Additionner l'erreur de reconstruction et le terme KL, puis rétropropager.

> [!TIP]
> **Reparamétrisation** : $z = \mu + \sigma \odot \varepsilon$ avec $\varepsilon \sim \mathcal{N}(0, I)$. L'aléa est sorti du calcul, le gradient traverse $\mu$ et $\sigma$.

> [!WARNING]
> Les images d'un VAE seul sont souvent floues. Les [modèles de diffusion](#dl-diffusion-models) comme Stable Diffusion s'en servent pour travailler dans un espace latent compressé.
