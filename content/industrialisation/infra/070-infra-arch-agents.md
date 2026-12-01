---
title: Schéma d'infrastructure — Plateforme d'agents IA
subgroup: Architectures de référence
---

Exemple d'architecture **locale** pour une **plateforme d'agents IA** — plusieurs agents spécialisés collaborent via un orchestrateur et un état partagé, exposée comme un service unique derrière des Guardrails.

![](../../diagrams/infra-arch-agents-1.svg)

> [!TIP]
> 👉 Ce pattern (orchestrateur + agents spécialisés + état partagé) correspond à un graphe LangGraph multi-agents avec `checkpointer` — cf. [Agents LLM](#aieng-agents) (onglet Industrialisation) pour le détail du Multi-Agent System.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ Workflow d'agents](https://tekio.org/exemplia/workflow-agents.html) (une réalisation exécutable, avec une partie de ces outils)
