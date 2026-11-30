---
title: Évaluer un Agent — au-delà des métriques LLM classiques
subgroup: Agents
---

Les métriques vues précédemment (Accuracy/F1, BLEU/ROUGE, Perplexité — cf. [Évaluer un LLM](#dl-transformer-evaluation), groupe Transformers) restent valables pour évaluer LE LLM sous-jacent. Évaluer un AGENT est plus difficile : il prend des actions, utilise des outils, raisonne en plusieurs étapes.

:::compare
- **Goal completion rate** : l'agent a-t-il atteint l'objectif final ?
- **Tool usage correctness** : a-t-il utilisé les bons outils, avec les bons arguments ?
- **Efficacité** : en combien d'étapes / de temps ?
- **Robustesse** : le comportement reste-t-il correct si l'input change légèrement ?
:::

> [!TIP]
> 👉 Des benchmarks comparent les modèles entre eux : **SWE-bench** (corriger de vrais bugs), **τ-bench** (dialoguer et agir avec des outils en respectant des règles), AgentBench ; MMLU pour les connaissances. Ils ne remplacent pas un jeu d'évaluation sur **ses propres tâches**.

> [!TIP]
> 👉 **Évaluer la trajectoire**, pas seulement la réponse : outils appelés, arguments, ordre, actions interdites. Ce que le code ne sait pas vérifier se confie à un **LLM juge**, lui-même validé contre des notes humaines.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ LLMOps](https://tekio.org/exemplia/llmops.html) (jeux de test, scorers, juges) · [MemorIA GCP ▸ Évaluer et sécuriser](https://tekio.org/memoria-gcp/evaluer-et-securiser.html) (rubriques, biais et validation du juge)
