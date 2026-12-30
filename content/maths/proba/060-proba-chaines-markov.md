---
title: Chaînes de Markov
notations: true
---

Modélise un système qui passe d'un **état** à un autre selon des probabilités de transition **fixes** — **propriété de Markov** : seul l'état **actuel** détermine les probabilités futures, peu importe comment on y est arrivé (pas de mémoire du passé).

```math
Q_{ij} = P(\text{état } j \text{ demain} \mid \text{état } i \text{ aujourd'hui})
```

**Matrice de transition Q** — chaque ligne i liste les probabilités de passer de l'état i vers chaque autre état ; chaque ligne **somme à 1** (l'état suivant est certain, même si on ne sait pas lequel).

```math
P_{t+1} = P_t \cdot Q \qquad P_{t+n} = P_0 \cdot Q^n
```

$P_t$ = vecteur ligne de probabilités d'être dans chaque état au temps t. Avancer d'un pas = multiplier par Q ; avancer de n pas = multiplier par $Q^n$ (ou répéter la multiplication n fois).

### Exemple : la météo

![Deux états et leurs transitions](../../diagrams/proba-markov.svg)

En partant d'un jour de soleil, $P_0 = (1, 0)$ :

| Jour | soleil | pluie |
|---|---|---|
| 1 | 0,9 | 0,1 |
| 2 | 0,86 | 0,14 |
| très loin | 0,833 | 0,167 |

La distribution stationnaire $\pi$ vérifie $\pi = \pi Q$ : ce qui sort du soleil égale ce qui y entre,
$0{,}1\,\pi_s = 0{,}5\,\pi_p$. Avec $\pi_s + \pi_p = 1$, on trouve $\pi_s = 5/6$, quel que soit le temps de départ.

> [!TIP]
> Beaucoup de chaînes convergent vers une **distribution stationnaire** ($P_{t+1} = P_t$, un point fixe de Q) après un grand nombre d'étapes — mais pas toutes (contre-exemple : un système à 2 états qui bascule à coup sûr à chaque étape ne converge jamais).

> [!TIP]
> Base du **PageRank** de Google (pages web = états, liens = transitions) et du **Markov Decision Process** en Reinforcement Learning (cf. [Reinforcement Learning](#rl-foundations)) — un environnement RL suppose justement que l'état actuel suffit à décider de la suite, sans historique.
