---
title: Loi de Poisson, lois continues & variances
---

```math
P(X=k) = e^{-\lambda}\,\dfrac{\lambda^k}{k!}
```

**Loi de Poisson(λ)** : nombre d'événements indépendants survenant à taux moyen constant sur un intervalle (requêtes par seconde, pannes par mois). Ex: λ=3 → $P(0)\approx 0.05$, $P(2)\approx 0.22$, $P(X>5)\approx 0.08$ (`scipy.stats.poisson`).

```math
f(x) = \dfrac{1}{b-a} \quad \text{pour } x\in[a,b]
```

**Loi uniforme(a,b)** : toutes les valeurs d'un intervalle sont également probables ($f$ est une **densité** : une probabilité est une aire sous la courbe, $P(X=x)=0$).

```math
P(T > t) = e^{-\lambda t}
```

**Loi exponentielle(λ)** : temps d'attente avant le prochain événement d'un processus de Poisson de taux λ. Ex: 3 requêtes par seconde → attente moyenne 1/3 s, et $P(T>1\,s)\approx 0.05$. **Sans mémoire** : avoir déjà attendu ne change rien à la suite (`scipy.stats.expon(scale=1/λ)`).

![Trois lois](../../diagrams/proba-lois-continues.svg)

```math
Var(X) = \mathbb{E}\big[(X-\mathbb{E}[X])^2\big] = \mathbb{E}[X^2] - \mathbb{E}[X]^2
```

**Variance** : dispersion théorique autour de l'espérance.

| Loi | Espérance | Variance |
|---|---|---|
| Bernoulli(p) | $p$ | $p(1-p)$ |
| Binomiale(n,p) | $np$ | $np(1-p)$ |
| Géométrique(p) | $1/p$ | $(1-p)/p^2$ |
| Poisson(λ) | $\lambda$ | $\lambda$ |
| Uniforme(a,b) | $(a+b)/2$ | $(b-a)^2/12$ |
| Exponentielle(λ) | $1/\lambda$ | $1/\lambda^2$ |

> [!TIP]
> Voir aussi les [lois discrètes](#proba-lois-discretes) et la [loi normale](#inference-loi-normale).
