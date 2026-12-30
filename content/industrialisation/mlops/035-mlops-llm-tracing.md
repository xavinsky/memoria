---
title: Tracer une application LLM — spans, coût, cache
subgroup: Évaluation & Monitoring des LLMs
notations: true
---

Une réponse enchaîne recherche, appels au modèle et outils : la **trace** enregistre cet enchaînement, un **span** par étape, avec entrées, sorties, durée et jetons consommés. C'est ce qui permet de dire *où* une mauvaise réponse a été fabriquée.

![Une trace](../../diagrams/ops-trace.svg)

:::compare
- **Outils** : [MLflow Tracing](https://mlflow.org/docs/latest/genai/tracing/), [Langfuse](https://langfuse.com/docs)
- **Standard** : [conventions OpenTelemetry pour l'IA générative](https://github.com/open-telemetry/semantic-conventions-genai), pour ne pas dépendre d'un outil
:::

```math
\text{coût} = n_{entrée} \times p_{entrée} + n_{sortie} \times p_{sortie}
```

**Coût d'une requête** — nombre de jetons × prix par jeton, entrée et sortie comptées séparément (la sortie est en général plus chère) ; à sommer sur **tous** les appels d'une même demande (agent, juge, reformulation).

**Exemple à prix fictifs**, 1 € le million de jetons en entrée et 5 € en sortie : une demande d'agent fait trois appels de
2 000, 3 000 et 4 000 jetons en entrée et 200, 200 et 500 en sortie. Elle coûte $9\,000 \times 1 + 900 \times 5$
millionièmes, soit 0,0135 €. L'historique renvoyé à chaque appel fait l'essentiel de l'entrée.

> [!TIP]
> **Cache de préfixe** (*prompt caching*) : quand les requêtes commencent par le même long texte (consignes, documents), le calcul de ce début est réutilisé, ce qui réduit latence et coût. Placer le contenu stable **au début** du prompt.

> [!WARNING]
> **Les traces contiennent les données des utilisateurs** : masquer avant d'écrire, restreindre l'accès, fixer une durée de conservation (cf. [AI Act & RGPD](#aisec-ai-act-rgpd)). Masquer l'entrée du modèle ne masque pas la trace.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ LLMOps](https://tekio.org/exemplia/llmops.html) (traces MLflow et évaluations)
