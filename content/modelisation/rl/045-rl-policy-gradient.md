---
title: Policy gradient & Actor-Critic
subgroup: Reinforcement Learning
notations: true
---

Au lieu d'apprendre des valeurs puis d'en déduire l'action, on apprend **directement la politique** $\pi_\theta(a|s)$. Adapté aux actions continues.

**REINFORCE** augmente la probabilité des actions suivies d'un bon retour $G_t$ :

```math
\nabla_\theta J = E \left[ \sum_t \nabla_\theta \log \pi_\theta(a_t|s_t) \, G_t \right]
```

$J(\theta)$ est le retour moyen de la politique. Le gradient s'obtient sans connaître l'environnement :
[démonstration](#math-rl-policy-gradient).

### REINFORCE

1. Jouer un épisode entier avec la politique actuelle.
2. Calculer le retour $G_t$ de chaque instant.
3. Pour chaque action jouée, augmenter $\log \pi_\theta(a_t \mid s_t)$ en proportion de $G_t$.
4. Recommencer avec la nouvelle politique.

![Avant et après](../../diagrams/rl-reinforce.svg)

**Exemple** : trois actions équiprobables, l'action 2 jouée avec un retour de 1 et un pas de 1. Le gradient de
$\log \pi$ sur les scores vaut $(-\tfrac13, \tfrac23, -\tfrac13)$, et la probabilité de l'action 2 passe de 0,33 à 0,58.

**PPO** limite chaque mise à jour grâce au rapport $\rho_t$ entre la nouvelle et l'ancienne probabilité de l'action :

```math
L = E\Big[\min\big(\rho_t A_t,\; \text{clip}(\rho_t,\, 1-\epsilon,\, 1+\epsilon)\, A_t\big)\Big]
```

$A_t$ est l'avantage, et « clip » ramène $\rho_t$ dans l'intervalle indiqué.

:::compare
- **Actor** : la politique, qui choisit l'action
- **Critic** : estime la valeur $V(s)$ et réduit la variance du gradient
:::

Le retour est remplacé par l'**avantage**, estimé par exemple par $r + \gamma V(s') - V(s)$ : l'action a-t-elle fait mieux que prévu ?

> [!TIP]
> **A2C**, **PPO** et **SAC** sont des méthodes actor-critic ; PPO borne en plus l'ampleur de chaque mise à jour de la politique (cf. [Stable Baselines3](#syn-rl-sb3)).
