---
title: GAN — générateur contre discriminateur
subgroup: Génération
notations: true
---

Deux réseaux entraînés l'un contre l'autre : le **générateur** $G$ fabrique des exemples à partir de bruit, le **discriminateur** $D$ essaie de les distinguer des vrais.

![Les deux réseaux s'entraînent l'un contre l'autre.](../../diagrams/nn-gan.svg)

Les deux réseaux s'entraînent l'un contre l'autre. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

```math
\min_G \max_D \; E_x[\log D(x)] + E_z[\log(1 - D(G(z)))]
```

$D(x)$ est la probabilité que le discriminateur donne à $x$ d'être vrai, $z$ un bruit tiré au hasard.

### L'algorithme

1. Tirer des vrais exemples, et fabriquer des faux avec $G$.
2. Corriger $D$ pour qu'il donne près de 1 aux vrais et près de 0 aux faux.
3. Fabriquer de nouveaux faux, et corriger $G$ pour que $D$ les prenne pour vrais.
4. Recommencer.

En pratique $G$ maximise $\log D(G(z))$, qui donne un gradient plus fort au début que la forme ci-dessus.
[Où mène cet affrontement](#math-dl-gan).

:::compare
- **GAN** : génération en une seule passe, donc rapide ; entraînement instable
- **[Diffusion](#dl-diffusion-models)** : génération en plusieurs étapes de débruitage ; entraînement plus stable, aujourd'hui le choix courant pour les images à partir de texte
:::

> [!WARNING]
> **Mode collapse** : le générateur ne produit plus que quelques variantes qui trompent le discriminateur. La loss seule ne dit pas la qualité des images.
