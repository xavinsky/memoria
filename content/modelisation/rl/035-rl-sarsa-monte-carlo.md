---
title: SARSA & Monte Carlo
subgroup: Reinforcement Learning
notations: true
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

### Sur un même pas

L'agent reçoit $r = 0$ et arrive en $s'$, où $Q(s', gauche) = 0{,}2$ et $Q(s', droite) = 0{,}8$. Par exploration, il
choisit ensuite *gauche*. Avec $\gamma = 0{,}9$ :

| Méthode | Cible |
|---|---|
| SARSA | $0 + 0{,}9 \times 0{,}2 = 0{,}18$ (l'action faite) |
| Q-Learning | $0 + 0{,}9 \times 0{,}8 = 0{,}72$ (la meilleure action) |
| Monte Carlo | attend la fin de l'épisode et prend le retour réel |

![L’exemple de la falaise](../../diagrams/rl-cliff.svg)

> [!TIP]
> SARSA apprend la valeur de la politique **suivie**, exploration comprise : plus prudent près des états dangereux. Q-Learning apprend la valeur de la politique **gloutonne**, quelle que soit celle qui explore.
