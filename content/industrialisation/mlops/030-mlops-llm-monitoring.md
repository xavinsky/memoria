---
title: Monitorer un LLM en prod — hallucinations, drift, LLM-as-a-judge
subgroup: Évaluation & Monitoring des LLMs
---

Une fois en prod, un LLM peut se dégrader **silencieusement** — pas d'erreur explicite comme un crash logiciel classique. La matière première du suivi est la [trace](#mlops-llm-tracing). D'où le besoin d'un monitoring dédié, en plus des métriques d'évaluation hors ligne classiques (Accuracy/F1, BLEU/ROUGE, Perplexité — cf. Modélisation ▸ Évaluer un LLM).

![La boucle de surveillance](../../diagrams/ops-monitoring.svg)

:::compare
- **Détection d'hallucinations** : le modèle génère une information fausse, présentée avec assurance — détectable via un second LLM "juge" ou des règles de cohérence factuelle par rapport aux sources (RAG)
- **Drift** : la distribution des requêtes ou des réponses change dans le temps par rapport aux données d'évaluation initiales — la performance se dégrade sans qu'aucun code n'ait changé (cas particulier LLM du [Data Drift / Concept Drift](#infra-drift), notion générale valable pour tout modèle ML, cf. page Infrastructure)
:::

L'**Évaluation automatisée (LLM-as-a-judge)** utilise un LLM (souvent plus puissant que celui évalué) pour noter la qualité d'une réponse selon des critères définis (pertinence, factualité, ton) — scalable comparé à une évaluation humaine systématique, mais hérite des biais du LLM juge lui-même.

| Ce qu'on suit | Signal d'alerte |
|---|---|
| Note du juge sur un échantillon | baisse durable |
| Part des réponses « je ne sais pas » | hausse : la base ne couvre plus les questions |
| Pouces vers le bas, reformulations, abandons | hausse |
| Longueur des réponses, coût par requête | saut après un changement de modèle ou de prompt |

> [!TIP]
> Sécurité et robustesse (gardes-fous / guardrails) font aussi partie du monitoring — cf. [LLM Guardrails](#aisec-llm-guardrails), mêmes détections réutilisées en blocage temps réel **et** en suivi de qualité dans le temps.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ LLMOps](https://tekio.org/exemplia/llmops.html) (traces et surveillance par des juges)
