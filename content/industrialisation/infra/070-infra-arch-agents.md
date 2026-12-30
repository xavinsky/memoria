---
title: Schéma d'infrastructure — Plateforme d'agents IA
subgroup: Architectures de référence
---

Exemple d'architecture **locale** pour une **plateforme d'agents IA** — plusieurs agents spécialisés collaborent via un orchestrateur et un état partagé, exposée comme un service unique derrière des Guardrails.

![](../../diagrams/infra-arch-agents-1.svg)

### Le parcours d'une demande

1. L'**orchestrateur** reçoit la demande et choisit l'agent à appeler.
2. L'agent raisonne et appelle ses **outils**, avec les seuls droits qu'il lui faut.
3. Le résultat rejoint l'**état partagé**, que les autres agents peuvent lire.
4. L'orchestrateur décide de continuer, de demander une confirmation ou de répondre.

Limiter le nombre d'étapes et la dépense par demande : une boucle qui tourne en rond coûte à chaque tour.

> [!TIP]
> Ce pattern (orchestrateur + agents spécialisés + état partagé) correspond à un graphe LangGraph multi-agents avec `checkpointer` — cf. [Agents LLM](#aieng-agents) (onglet Industrialisation) pour le détail du Multi-Agent System.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Workflow d'agents](https://tekio.org/exemplia/workflow-agents.html) (une réalisation exécutable, avec une partie de ces outils)
