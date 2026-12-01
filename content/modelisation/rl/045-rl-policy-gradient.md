---
title: Policy gradient & Actor-Critic
subgroup: Reinforcement Learning
---

Au lieu d'apprendre des valeurs puis d'en déduire l'action, on apprend **directement la politique** $\pi_\theta(a|s)$. Adapté aux actions continues.

**REINFORCE** augmente la probabilité des actions suivies d'un bon retour $G_t$ :

```math
\nabla_\theta J = E \left[ \sum_t \nabla_\theta \log \pi_\theta(a_t|s_t) \, G_t \right]
```

:::compare
- **Actor** : la politique, qui choisit l'action
- **Critic** : estime la valeur $V(s)$ et réduit la variance du gradient
:::

Le retour est remplacé par l'**avantage**, estimé par exemple par $r + \gamma V(s') - V(s)$ : l'action a-t-elle fait mieux que prévu ?

> [!TIP]
> **A2C**, **PPO** et **SAC** sont des méthodes actor-critic ; PPO borne en plus l'ampleur de chaque mise à jour de la politique (cf. [Stable Baselines3](#syn-rl-sb3)).
