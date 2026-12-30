---
title: "VAE : le terme KL"
notations: true
---

On mesure l'écart entre la loi encodée $q = \mathcal N(\mu, \sigma^2)$ et la loi voulue $p = \mathcal N(0, 1)$, pour une
dimension latente. Modèle : [VAE](#dl-vae).

```math
KL(q \,\|\, p) = E_{z \sim q}\big[\log q(z) - \log p(z)\big]
```

::::derivation {start=1}

:::step Écrire les deux log-densités

```math
\log q(z) = -\tfrac12 \log(2\pi\sigma^2) - \frac{(z-\mu)^2}{2\sigma^2}
\qquad
\log p(z) = -\tfrac12 \log(2\pi) - \frac{z^2}{2}
```
:::

:::step Faire la différence

```math
\log q(z) - \log p(z) = -\tfrac12 \log \sigma^2 - \frac{(z-\mu)^2}{2\sigma^2} + \frac{z^2}{2}
```
:::

:::step Prendre la moyenne sous q

Sous $q$, $E[(z-\mu)^2] = \sigma^2$ et $E[z^2] = \mu^2 + \sigma^2$ :

```math
KL = -\tfrac12 \log \sigma^2 - \tfrac12 + \frac{\mu^2 + \sigma^2}{2} = \tfrac12\big(\mu^2 + \sigma^2 - 1 - \log \sigma^2\big)
```
:::

::::

Il vaut 0 pour $\mu = 0$ et $\sigma = 1$, et croît dès qu'on s'en écarte. Les dimensions étant indépendantes, on les
additionne.
