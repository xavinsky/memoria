---
title: "Diffusion : sauter directement au pas t"
notations: true
---

Un pas de bruitage, avec $\alpha_t = 1 - \beta_t$ et $\varepsilon_t \sim \mathcal N(0, I)$. Modèle :
[Diffusion](#dl-diffusion-models).

```math
x_t = \sqrt{\alpha_t}\, x_{t-1} + \sqrt{1 - \alpha_t}\, \varepsilon_t
```

::::derivation {start=1}

:::step Enchaîner deux pas

```math
x_t = \sqrt{\alpha_t \alpha_{t-1}}\, x_{t-2} + \sqrt{\alpha_t (1 - \alpha_{t-1})}\, \varepsilon_{t-1} + \sqrt{1 - \alpha_t}\, \varepsilon_t
```
:::

:::step Réunir les deux bruits

La somme de deux gaussiennes indépendantes est gaussienne, et les variances s'ajoutent :

```math
\alpha_t(1 - \alpha_{t-1}) + (1 - \alpha_t) = 1 - \alpha_t\, \alpha_{t-1}
```

On peut donc remplacer les deux par un seul bruit $\varepsilon$ de cette variance.
:::

:::step Généraliser

En remontant jusqu'à $x_0$, avec $\bar\alpha_t = \alpha_1 \alpha_2 \cdots \alpha_t$ :

```math
x_t = \sqrt{\bar\alpha_t}\, x_0 + \sqrt{1 - \bar\alpha_t}\, \varepsilon
```
:::

::::

Quand $t$ grandit, $\bar\alpha_t$ tend vers 0 : il ne reste que du bruit, quelle que soit l'image de départ.
