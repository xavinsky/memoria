---
title: Évaluer un Agent — au-delà des métriques LLM classiques
subgroup: Agents
notations: true
---

Les métriques vues précédemment (Accuracy/F1, BLEU/ROUGE, Perplexité — cf. [Évaluer un LLM](#dl-transformer-evaluation)) restent valables pour évaluer **le** LLM sous-jacent. Évaluer un **agent** est plus difficile : il prend des actions, utilise des outils, raisonne en plusieurs étapes.

![Ce qu’on évalue](../../diagrams/ai-agent-eval.svg)

:::compare
- **Goal completion rate** : l'agent a-t-il atteint l'objectif final ?
- **Tool usage correctness** : a-t-il utilisé les bons outils, avec les bons arguments ?
- **Efficacité** : en combien d'étapes / de temps ?
- **Robustesse** : le comportement reste-t-il correct si l'input change légèrement ?
:::

### Combien de cas de test

Un taux de réussite mesuré sur $n$ cas est incertain ([démonstration](#math-ml-proportion)) :

```math
\hat p \pm 1{,}96 \sqrt{\frac{\hat p\,(1 - \hat p)}{n}}
```

17 réussites sur 20 donnent $0{,}85 \pm 0{,}16$ : passer à 18 sur 20 ne prouve rien. Sur 200 cas, la marge tombe à
$\pm 0{,}05$. Un agent n'étant pas déterministe, rejouer chaque cas plusieurs fois.

> [!TIP]
> Des benchmarks comparent les modèles entre eux : **SWE-bench** (corriger de vrais bugs), **τ-bench** (dialoguer et agir avec des outils en respectant des règles), AgentBench ; MMLU pour les connaissances. Ils ne remplacent pas un jeu d'évaluation sur **ses propres tâches**.

> [!TIP]
> **Évaluer la trajectoire**, pas seulement la réponse : outils appelés, arguments, ordre, actions interdites. Ce que le code ne sait pas vérifier se confie à un **LLM juge**, lui-même validé contre des notes humaines.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ LLMOps](https://tekio.org/exemplia/llmops.html) (jeux de test, scorers, juges) · [MemorIA GCP ▸ Évaluer et sécuriser](https://tekio.org/memoria-gcp/evaluer-et-securiser.html) (rubriques, biais et validation du juge)
