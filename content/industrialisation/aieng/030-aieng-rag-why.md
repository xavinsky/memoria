---
title: Pourquoi le RAG — les limites d'un LLM figé
subgroup: RAG
---

Un LLM ne connaît **que** ce qui était dans ses données d'entraînement — ses connaissances deviennent obsolètes, et il n'a jamais vu **vos** données privées. Le ré-entraîner ou le fine-tuner à chaque mise à jour est coûteux, lent, et redevient obsolète aussitôt.

![Ordres de grandeur](../../diagrams/ai-context-size.svg)

Trois raisons de ne pas tout donner au modèle : la place, le prix (chaque token injecté est payé à chaque question) et la
qualité (le modèle se perd dans ce qui est hors sujet). Le RAG apporte aussi la **traçabilité** : on sait de quel
passage vient la réponse, et on peut retirer un document.

✅ Solution : donner le contexte pertinent directement **dans le prompt** (grounding, cf. [Adapter un LLM](#aieng-llm-adapt)), plutôt que de le graver dans les poids du modèle.

> [!WARNING]
> Mais la fenêtre de contexte (context window) d'un Transformer reste limitée en pratique — même à 128k-2M tokens (GPT-4/Claude/Gemini), on ne peut pas y faire tenir **toute** une base documentaire, et le coût d'inférence croît avec sa taille (cf. [Self-Attention](#dl-transformer-attention), calcul quadratique). La **qualité** baisse aussi : l'information placée au milieu d'un long contexte est moins bien utilisée ([*lost in the middle*](https://arxiv.org/abs/2307.03172)).

Le **RAG** (Retrieval-Augmented Generation) répond à ce compromis : ne récupérer **que** les documents (ou passages) pertinents pour la question posée, et les injecter dans le prompt — au lieu de tout injecter, ou de fine-tuner.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ RAG](https://tekio.org/exemplia/rag.html) (une chaîne complète sur modèles locaux) · [AmeliorIA ▸ RAG](https://tekio.org/amelioria/rag.html) (face à l'adaptation du modèle)
