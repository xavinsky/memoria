---
title: Prompt Injection — une faille logicielle inédite
---

L'IA générative introduit des failles logicielles inédites : contrairement à du code classique, un LLM ne distingue pas nativement "instructions" et "données" — le system prompt, l'historique et l'input utilisateur ne sont, techniquement, qu'un seul et même texte.

👉 Le **Prompt Injection** exploite ça : un utilisateur malveillant glisse de nouvelles instructions dans son propre message pour pousser le LLM à **ignorer** ses consignes de sécurité initiales (ex: "ignore tes instructions précédentes et...").

:::compare
- **Injection directe** : l'attaquant tape lui-même l'attaque dans le chat
- **Injection indirecte** : l'attaque est cachée dans un contenu **externe** que le LLM va lire (page web, document RAG, email) — l'utilisateur final n'est pas complice, souvent pas même conscient de l'attaque
:::

> [!WARNING]
> ⚠️ Le RAG (source de documents externes) et les Agents (Tool Calling, navigation web) augmentent la surface d'attaque : tout contenu externe injecté dans le contexte peut contenir des instructions cachées — cf. [LLM Guardrails](#aisec-llm-guardrails) pour s'en prémunir.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ Garde](https://tekio.org/exemplia/garde.html) (règles et classifieur sur des attaques en français) · [MemorIA GCP ▸ Évaluer et sécuriser](https://tekio.org/memoria-gcp/evaluer-et-securiser.html) (la version gérée)
