---
title: Deep Q-Network (DQN) — dépasser la Q-table
subgroup: Reinforcement Learning
notations: true
---

Le **DQN** remplace la Q-table par un **réseau de neurones** : au lieu de stocker une valeur Q par paire (état, action) dans un tableau, le réseau prend un état en entrée et prédit directement les Q-values de toutes les actions possibles — exactement comme un CNN peut estimer un état à partir d'une image brute (cf. [Convolution](#dl-cnn-convolution)).

:::compare
- **Q-Learning (table)** : traite chaque état séparément — ingérable pour de grands espaces d'états (ex: pixels)
- **DQN (réseau de neurones)** : généralise entre états similaires — passe à l'échelle sur des environnements complexes (jeux vidéo, robotique)
:::

![Le fonctionnement d'un DQN](../../diagrams/rl-dqn.svg)

La perte rapproche la valeur prédite de la cible, calculée avec une copie figée des poids, $\theta^-$ :

```math
L(\theta) = E\Big[\big(r + \gamma \max_{a'} Q_{\theta^-}(s', a') - Q_\theta(s,a)\big)^2\Big]
```

### L'algorithme

1. Choisir une action par ε-greedy à partir de $Q_\theta(s, \cdot)$, l'exécuter.
2. Ranger $(s, a, r, s')$ dans la mémoire (*experience replay*).
3. Tirer un lot au hasard dans la mémoire : des exemples moins corrélés.
4. Calculer les cibles avec le **réseau cible**, puis corriger $\theta$ par [descente de gradient](#dl-training-loss-optim).
5. De temps en temps, recopier $\theta$ dans $\theta^-$.

> [!TIP]
> Au-delà du DQN, d'autres familles d'algorithmes existent (Policy Gradient, PPO, A2C...) — cf. bibliothèques Gymnasium (environnements) et Stable Baselines3 (algorithmes), page Syntaxes.

:::compare
- **DQN — value-based** : apprend la Q-value de chaque action puis en déduit la policy (toujours la meilleure) — efficace en données car il réutilise ses expériences passées (off-policy), mais limité aux espaces d'**actions discrètes** (un nombre fini de choix) ; son entraînement est instable, ce qu'atténuent l'experience replay et le target network
- **PPO — policy-based (Policy Gradient)** : ajuste la policy **directement** et progressivement (avec un clipping qui limite l'ampleur des mises à jour) — accepte des actions discrètes comme **continues** (ex: angle de direction, force appliquée) et progresse régulièrement, mais demande plus d'interactions (on-policy). Pour des actions continues, **SAC**, **TD3** et **DDPG** (off-policy) sont les autres options
:::
