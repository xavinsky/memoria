---
title: GAN — générateur contre discriminateur
subgroup: Génération
---

Deux réseaux entraînés l'un contre l'autre : le **générateur** $G$ fabrique des exemples à partir de bruit, le **discriminateur** $D$ essaie de les distinguer des vrais.

![Les deux réseaux s'entraînent l'un contre l'autre.](../../diagrams/nn-gan.svg)

Les deux réseaux s'entraînent l'un contre l'autre. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

```math
\min_G \max_D \; E_x[\log D(x)] + E_z[\log(1 - D(G(z)))]
```

:::compare
- **GAN** : génération en une seule passe, donc rapide ; entraînement instable
- **[Diffusion](#dl-diffusion-models)** : génération en plusieurs étapes de débruitage ; entraînement plus stable, aujourd'hui le choix courant pour les images à partir de texte
:::

> [!WARNING]
> **Mode collapse** : le générateur ne produit plus que quelques variantes qui trompent le discriminateur. La loss seule ne dit pas la qualité des images.
