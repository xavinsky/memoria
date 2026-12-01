---
title: Modèles de diffusion — génération d'images (Stable Diffusion)
subgroup: Génération
---

Un **modèle de diffusion** génère une image en partant de **bruit pur** et en le débruitant progressivement, guidé par un prompt texte — principe derrière Stable Diffusion, DALL-E, Midjourney...

> [!TIP]
> 👉 **Diffusion latente** : Stable Diffusion ne travaille pas sur les pixels mais dans l'**espace latent** d'un autoencodeur variationnel (VAE), bien plus petit — c'est ce qui le rend exécutable sur un GPU grand public. L'image latente débruitée est ensuite décodée par le VAE.

1. **Forward diffusion** (entraînement uniquement) : ajouter progressivement du bruit gaussien à une image réelle, jusqu'à obtenir du bruit pur
2. Un réseau (UNet, ou un Transformer — **DiT** — dans des modèles comme Stable Diffusion 3 et Flux) apprend à **prédire** ce bruit à chaque étape, conditionné par l'**embedding du prompt texte** (cf. [Embedding](#dl-nlp-word-representation))
3. **Reverse diffusion** (génération) : partir de bruit aléatoire, puis retirer itérativement le bruit prédit par le réseau à chaque pas, jusqu'à obtenir une image nette

> [!TIP]
> 👉 Deux hyperparamètres clés : `num_inference_steps` = nombre d'étapes de débruitage (plus haut = image plus nette, mais plus lent) ; `guidance_scale` = force du **classifier-free guidance**, la fidélité au prompt (plus haut = suit le texte plus strictement, au prix d'images moins naturelles/variées).
