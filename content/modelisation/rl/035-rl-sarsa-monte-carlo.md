---
title: SARSA & Monte Carlo
subgroup: Reinforcement Learning
---

Trois façons de mettre à jour la même table $Q$, qui diffèrent par la **cible** visée.

| Méthode | Cible | Mise à jour |
|---|---|---|
| **Monte Carlo** | retour réellement obtenu $G_t$ | à la fin de l'épisode |
| **SARSA** (*on-policy*) | $r + \gamma Q(s', a')$, avec l'action $a'$ réellement choisie | à chaque pas |
| [**Q-Learning**](#rl-q-learning) (*off-policy*) | $r + \gamma \max_{a'} Q(s', a')$ | à chaque pas |

```math
Q(s,a) \leftarrow Q(s,a) + \alpha \, \big( \text{cible} - Q(s,a) \big)
```

> [!TIP]
> SARSA apprend la valeur de la politique **suivie**, exploration comprise : plus prudent près des états dangereux. Q-Learning apprend la valeur de la politique **gloutonne**, quelle que soit celle qui explore.
