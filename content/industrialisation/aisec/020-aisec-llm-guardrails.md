---
title: LLM Guardrails — NeMo Guardrails, Llama Guard
notations: true
---

Les **LLM Guardrails** sont des briques logicielles intermédiaires — des "firewalls de texte" — placées entre l'utilisateur et le LLM, pour filtrer les entrées toxiques/malveillantes (cf. [Prompt Injection](#aisec-prompt-injection)) et empêcher le modèle de divulguer des données confidentielles ou son propre system prompt.

![Les rails](../../diagrams/sec-guardrails.svg)

:::compare
- **Input rail** : filtre l'entrée **avant** qu'elle n'atteigne le LLM (détection d'injection, de contenu toxique)
- **Dialog rail** : contraint le LLM à rester dans un périmètre de sujets autorisés
- **Output rail** : filtre la réponse générée **après** coup, avant de la renvoyer à l'utilisateur (fuite de données, contenu inapproprié)
:::

:::compare
- **NeMo Guardrails** : framework open-source (NVIDIA) — définit des règles programmables (scripts Colang) qui encadrent les échanges avec le LLM
- **Llama Guard** : un LLM (Meta) lui-même fine-tuné pour **classifier** si un contenu (entrée ou sortie) est sûr ou non selon des catégories de risque prédéfinies
:::

### Ce que vaut un filtre

Un filtre se trompe des deux côtés. Avec 1 % de demandes hostiles, un détecteur qui en attrape 95 % et bloque à tort 2 %
des demandes normales donne, sur 10 000 demandes : 95 attaques bloquées, 5 passées, 198 demandes légitimes refusées. Un
blocage sur trois seulement est justifié :

```math
P(\text{attaque} \mid \text{bloqué}) = \frac{0{,}95 \times 0{,}01}{0{,}95 \times 0{,}01 + 0{,}02 \times 0{,}99} = 0{,}32
```

C'est le [théorème de Bayes](#proba-bayes-naive-bayes) : quand ce qu'on cherche est rare, le taux de fausses alertes
domine. Mesurer les deux taux sur son propre trafic.

> [!TIP]
> Les guardrails recoupent le monitoring des LLMs en prod (cf. [Monitorer un LLM en prod](#mlops-llm-monitoring)) : les mêmes détections (hallucination, contenu toxique) alimentent à la fois un blocage temps réel (guardrail) et un suivi de qualité dans le temps (monitoring).

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Garde](https://tekio.org/exemplia/garde.html) (règles, Presidio, Llama Guard, LLM juge) · [MemorIA GCP ▸ Évaluer et sécuriser](https://tekio.org/memoria-gcp/evaluer-et-securiser.html) (Model Armor et filtres)
