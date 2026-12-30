---
title: Applications — compression, génération, débruitage
subgroup: LLM
subsubgroup: Autoencoder
---

:::compare
- **Compression** : l'espace latent **est** une version compressée de l'input (ex: une image de 784 pixels réduite à 2 valeurs) — bien plus compact, au prix d'une perte d'information
- **Génération** : le décodeur **seul** peut servir de générateur, mais l'espace latent d'un autoencodeur classique n'est pas régularisé — un point pris au hasard peut ne rien donner de plausible. Le **VAE** (Variational Autoencoder) encode chaque entrée en une distribution, rapprochée d'une loi normale pendant l'entraînement : on peut alors tirer des points de cet espace pour générer
- **Débruitage (Denoising)** : entraîner avec une entrée **bruitée** mais une target **propre** — le modèle apprend à retirer le bruit plutôt qu'à le reproduire
:::

![Débruiter](../../diagrams/dl-denoising.svg)

**Détection d'anomalies** : entraîné sur des données normales, l'autoencodeur reconstruit mal ce qu'il n'a jamais vu. Une
erreur de reconstruction élevée signale un cas suspect (cf. [Anomalies](#ml-anomaly-detection)).

> [!WARNING]
> Choisir la taille de l'espace latent est un compromis (méthode du coude, cf. [PCA](#ml-pca)) : trop petite → perte d'info excessive (reconstruction dégradée) ; trop grande (proche de la dimension d'origine) → aucune vraie compression, pas d'intérêt.
