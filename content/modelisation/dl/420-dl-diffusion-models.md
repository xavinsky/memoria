---
title: Modèles de diffusion — génération d'images (Stable Diffusion)
subgroup: Génération
notations: true
---

Un **modèle de diffusion** génère une image en partant de **bruit pur** et en le débruitant progressivement, guidé par un prompt texte — principe derrière Stable Diffusion, DALL-E, Midjourney...

> [!TIP]
> **Diffusion latente** : Stable Diffusion ne travaille pas sur les pixels mais dans l'**espace latent** d'un autoencodeur variationnel (VAE), bien plus petit — c'est ce qui le rend exécutable sur un GPU grand public. L'image latente débruitée est ensuite décodée par le VAE.

1. **Forward diffusion** (entraînement uniquement) : ajouter progressivement du bruit gaussien à une image réelle, jusqu'à obtenir du bruit pur
2. Un réseau (UNet, ou un Transformer — **DiT** — dans des modèles comme Stable Diffusion 3 et Flux) apprend à **prédire** ce bruit à chaque étape, conditionné par l'**embedding du prompt texte** (cf. [Embedding](#dl-nlp-word-representation))
3. **Reverse diffusion** (génération) : partir de bruit aléatoire, puis retirer itérativement le bruit prédit par le réseau à chaque pas, jusqu'à obtenir une image nette

![Les deux sens de la diffusion](../../diagrams/dl-diffusion.svg)

### Les équations

À chaque pas $t$, on atténue l'image et on ajoute un bruit gaussien $\varepsilon$, dosé par $\beta_t$. On peut sauter
directement au pas $t$ ([démonstration](#math-dl-diffusion)) :

```math
x_t = \sqrt{\bar\alpha_t}\, x_0 + \sqrt{1 - \bar\alpha_t}\, \varepsilon
\qquad
\bar\alpha_t = \prod_{s=1}^{t} (1 - \beta_s)
```

**Entraînement** : prendre une image, tirer un pas $t$ et un bruit $\varepsilon$, former $x_t$, et apprendre au réseau
$\varepsilon_\theta$ à retrouver le bruit :

```math
L = \lVert \varepsilon - \varepsilon_\theta(x_t, t, c) \rVert^2
```

$c$ est la description texte. Le **classifier-free guidance** combine la prédiction sans texte et avec texte, avec une
force $w$ (`guidance_scale`) :

```math
\hat\varepsilon = \varepsilon_\theta(x_t, t) + w\,\big(\varepsilon_\theta(x_t, t, c) - \varepsilon_\theta(x_t, t)\big)
```

> [!TIP]
> Deux hyperparamètres clés : `num_inference_steps` = nombre d'étapes de débruitage (plus haut = image plus nette, mais plus lent) ; `guidance_scale` = force du **classifier-free guidance**, la fidélité au prompt (plus haut = suit le texte plus strictement, au prix d'images moins naturelles/variées).
