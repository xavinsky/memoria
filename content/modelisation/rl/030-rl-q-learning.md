---
title: Q-Learning — apprendre la valeur d'une action
subgroup: Reinforcement Learning
notations: true
---

Une **Value Function** estime à quel point une situation ou une décision est bonne :

:::compare
- **V(s) — State Value Function** : à quel point est-il bon d'être dans l'état s ?
- **Q(s,a) — State-Action Value Function** : à quel point est-il bon de prendre l'action a dans l'état s ? (Q = Quality)
:::

Si l'agent connaissait Q pour toute paire (état, action), sa policy serait triviale : toujours choisir l'action de plus haut Q. Le **Q-Learning** apprend cette fonction en construisant une **Q-table**, mise à jour à chaque interaction via l'**équation de Bellman** :

```math
Q(s,a) \leftarrow Q(s,a) + \alpha\Big[R(s,a) + \gamma \max_{a'} Q(s',a') - Q(s,a)\Big]
```

$\alpha$ (learning rate) contrôle l'ampleur de la mise à jour (haut = rapide mais instable, bas = stable mais lent) ; $\gamma$ (discount factor, < 1) pondère les récompenses futures par rapport à l'immédiate (proche de 1 = vision long terme, proche de 0 = récompense immédiate priorisée).

D'où vient cette règle : [équations de Bellman](#math-rl-bellman).

### L'algorithme

1. Remplir la table $Q$ de zéros.
2. Dans l'état $s$, choisir $a$ par [ε-greedy](#rl-exploration-exploitation).
3. Exécuter $a$, observer $r$ et le nouvel état $s'$.
4. Calculer la **cible** $r + \gamma \max_{a'} Q(s', a')$ (seulement $r$ si $s'$ est final).
5. Rapprocher $Q(s,a)$ de la cible d'une fraction $\alpha$.
6. Recommencer jusqu'à la fin de l'épisode, puis un nouvel épisode.

### Exemple : un couloir de quatre cases

L'agent part de A et avance à droite ; arriver en D rapporte 1.

![La valeur remonte d'une case à chaque épisode](../../diagrams/rl-qlearning.svg)

À l'épisode 2, en B : la cible est $0 + 0{,}9 \times 0{,}5 = 0{,}45$, et $Q(B)$ passe de 0 à $0{,}225$. La récompense
**remonte** peu à peu vers le départ, jusqu'à $Q(A) = 0{,}9^2 = 0{,}81$.

> [!WARNING]
> La Q-table grandit avec le nombre d'états × d'actions — impraticable pour des environnements grands ou continus (ex: des pixels d'image). Adapté seulement aux petits environnements discrets.

> [!TIP]
> Implémentation "à la main" (sans bibliothèque RL) — cf. page Syntaxes ▸ [Q-Learning manuel](#syn-rl-qlearning).
