---
title: RL & préférences humaines — RLHF, DPO
subgroup: Reinforcement Learning
notations: true
---

Pour un assistant, la « bonne réponse » ne s'écrit pas en une formule : on part de **préférences** entre deux réponses à une même question.

:::compare
- **RLHF** : un modèle de récompense est appris sur les préférences, puis le LLM est optimisé contre lui par [RL](#rl-policy-gradient) (souvent PPO), en restant proche du modèle de départ
- **DPO** : pas de modèle de récompense ni de boucle RL ; une loss de classification directement sur les paires préférée / rejetée
:::

Loss DPO, avec $y_w$ la réponse préférée, $y_l$ la rejetée et $\pi_{ref}$ le modèle de départ gelé :

```math
L = - E \left[ \log \sigma \Big( \beta \big( \log \tfrac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)} - \log \tfrac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)} \big) \Big) \right]
```

$\beta$ règle la sévérité, et $\sigma$ est la [sigmoïde](#math-regression-sigmoide). Au départ
$\pi_\theta = \pi_{ref}$ : les deux rapports sont nuls et la perte vaut $\log 2 \approx 0{,}69$. Si la réponse préférée
gagne 1 en log-probabilité et la rejetée perd 1, avec $\beta = 1$ la perte tombe à $\log(1 + e^{-2}) \approx 0{,}13$.

> [!WARNING]
> Le modèle apprend ce que les annotateurs **préfèrent**, pas ce qui est vrai : complaisance et réponses longues sont des dérives connues.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Optimisation des préférences](https://tekio.org/amelioria/optimisation-preferences.html).
