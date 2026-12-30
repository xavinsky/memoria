---
title: Équations de Bellman
notations: true
---

La valeur d'un état est le retour moyen qu'on en attend en suivant la politique $\pi$. Modèles :
[Q-Learning](#rl-q-learning).

```math
V^\pi(s) = E_\pi\big[G_t \mid s_t = s\big]
\qquad
Q^\pi(s,a) = E_\pi\big[G_t \mid s_t = s, a_t = a\big]
```

::::derivation {start=1}

:::step Séparer la première récompense

```math
G_t = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \dots = r_{t+1} + \gamma\, G_{t+1}
```
:::

:::step Prendre la moyenne

La valeur d'un état est la récompense immédiate plus la valeur actualisée de l'état suivant :

```math
V^\pi(s) = E_\pi\big[r_{t+1} + \gamma V^\pi(s_{t+1}) \mid s_t = s\big]
```
:::

:::step La politique optimale

La meilleure politique choisit, dans chaque état, l'action de plus grande valeur :

```math
Q^*(s,a) = E\big[r_{t+1} + \gamma \max_{a'} Q^*(s_{t+1}, a') \mid s_t = s, a_t = a\big]
```
:::

:::step L'apprendre par essais

On ne connaît pas cette moyenne, mais chaque pas en donne un échantillon $r + \gamma \max_{a'} Q(s', a')$. On déplace
l'estimation d'une fraction $\alpha$ vers lui :

```math
Q(s,a) \leftarrow Q(s,a) + \alpha\big(r + \gamma \max_{a'} Q(s',a') - Q(s,a)\big)
```
:::

::::

Pour une table finie, avec $\gamma < 1$, des couples $(s,a)$ visités indéfiniment et des $\alpha$ qui décroissent ni trop
vite ni trop lentement, cette mise à jour converge vers $Q^*$ (résultat de Watkins et Dayan, admis ici).
