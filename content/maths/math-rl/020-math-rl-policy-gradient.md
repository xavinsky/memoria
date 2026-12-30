---
title: "Policy gradient : le théorème"
notations: true
---

$\tau$ est un épisode complet, $p_\theta(\tau)$ sa probabilité sous la politique $\pi_\theta$, $R(\tau)$ son retour. On
veut le gradient de $J(\theta) = E[R(\tau)]$. Modèle : [Policy gradient](#rl-policy-gradient).

::::derivation {start=1}

:::step Écrire la moyenne comme une somme

```math
\nabla_\theta J = \nabla_\theta \sum_\tau p_\theta(\tau) R(\tau) = \sum_\tau \nabla_\theta p_\theta(\tau)\, R(\tau)
```
:::

:::step L'astuce du logarithme

Comme $\nabla \log p = \nabla p / p$ :

```math
\nabla_\theta J = \sum_\tau p_\theta(\tau)\, \nabla_\theta \log p_\theta(\tau)\, R(\tau) = E\big[\nabla_\theta \log p_\theta(\tau)\, R(\tau)\big]
```

C'est de nouveau une moyenne : on peut l'estimer en jouant des épisodes.
:::

:::step L'environnement disparaît

```math
p_\theta(\tau) = p(s_0) \prod_t \pi_\theta(a_t \mid s_t)\, p(s_{t+1} \mid s_t, a_t)
```

Seule la politique dépend de $\theta$ :

```math
\nabla_\theta \log p_\theta(\tau) = \sum_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)
```
:::

:::step Ne garder que le futur

Une action ne change pas les récompenses passées : on remplace $R(\tau)$ par le retour $G_t$ à partir de l'instant $t$
(les termes retirés ont une moyenne nulle).

```math
\nabla_\theta J = E\Big[\sum_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)\, G_t\Big]
```
:::

::::

Retrancher à $G_t$ une référence qui ne dépend que de l'état, comme $V(s_t)$, ne change pas la moyenne et **réduit la
variance** : c'est le rôle du *critic*.
