---
title: "AR et MA : d'où viennent les ACF"
notations: true
---

$\epsilon_t$ est un bruit blanc : moyenne 0, variance $\sigma^2$, sans corrélation d'un instant à l'autre. Modèles :
[AR et MA](#ml-ts-ar-ma).

## AR(1) : une décroissance géométrique

$Y_t = \beta\, Y_{t-1} + \epsilon_t$, avec $\lvert\beta\rvert < 1$ (série centrée).

::::derivation {start=1}

:::step Multiplier par une valeur passée

On multiplie par $Y_{t-k}$, avec $k \geq 1$, et on prend la moyenne. Le choc $\epsilon_t$ est indépendant du passé :

```math
\gamma_k = E[Y_t Y_{t-k}] = \beta\, E[Y_{t-1} Y_{t-k}] + 0 = \beta\, \gamma_{k-1}
```

$\gamma_k$ est l'autocovariance au lag $k$.
:::

:::step Dérouler

```math
ACF(k) = \frac{\gamma_k}{\gamma_0} = \beta^k
```
:::

::::

La PACF, elle, s'arrête à 1 : une fois $Y_{t-1}$ connu, $Y_{t-2}$ n'apporte rien.

## MA(1) : une coupure nette

$Y_t = \epsilon_t + \phi\, \epsilon_{t-1}$.

```math
\gamma_0 = (1 + \phi^2)\, \sigma^2
\qquad
\gamma_1 = E\big[(\epsilon_t + \phi \epsilon_{t-1})(\epsilon_{t-1} + \phi \epsilon_{t-2})\big] = \phi\, \sigma^2
\qquad
\gamma_k = 0 \ (k \geq 2)
```

Au-delà d'un pas, les deux valeurs n'ont plus aucun choc en commun :

```math
ACF(1) = \frac{\phi}{1 + \phi^2}
\qquad
ACF(k) = 0 \ (k \geq 2)
```
