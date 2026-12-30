---
title: MCP (Model Context Protocol) — standardiser l'accès aux outils
subgroup: Agents
---

Avant MCP, connecter un agent à N outils/sources de données demandait autant d'intégrations sur-mesure que de combinaisons agent × outil (le **problème M×N**) — chaque framework devait réécrire son propre connecteur pour chaque API/base de données. Le **MCP** (Anthropic, novembre 2024) résout ça en standardisant l'accès : un outil exposé **une seule fois** via un serveur MCP devient utilisable par **n'importe quel** agent compatible MCP, sans code de connexion dédié : M×N intégrations deviennent M+N.

![Le problème M × N](../../diagrams/ai-mcp.svg)

:::compare
- **MCP Server** : expose des Tools (fonctions appelables, cf. [Tool Calling](#aieng-tool-calling)), des Resources (données consultables) et des Prompts (templates réutilisables) — un serveur par source/outil (ex: un serveur GitHub, un serveur PostgreSQL, un serveur Slack)
- **MCP Client** : intégré dans l'application agent (Claude, un IDE, un framework custom...) — découvre les capacités d'un serveur MCP et les rend disponibles au LLM, via un protocole standard (JSON-RPC)
:::

**Un échange**, simplifié :

```
client → serveur   {"method": "tools/list"}
serveur → client   un outil « chercher_ticket », sa description, le schéma de ses arguments
client → serveur   {"method": "tools/call",
                    "params": {"name": "chercher_ticket", "arguments": {"id": "T-102"}}}
serveur → client   le contenu du ticket
```

> [!TIP]
> MCP ne remplace pas le Tool Calling — il en standardise le **câblage**. Le Tool Calling reste la capacité du LLM à choisir quelle fonction appeler ; MCP est le protocole qui permet à cette fonction d'être exposée une seule fois et réutilisée par n'importe quel agent, plutôt que réécrite pour chacun — un peu comme un port USB-C plutôt qu'un câble propriétaire par paire modèle/outil. Devenu un standard de facto adopté au-delà d'Anthropic (OpenAI, Google, Microsoft).

> [!TIP]
> **Transports** (cf. [spécification](https://modelcontextprotocol.io/specification)) : **stdio** pour un serveur local lancé par le client, **Streamable HTTP** pour un serveur distant, avec authentification.

> [!WARNING]
> **Un serveur MCP tiers est du code et du texte non fiables** : ses descriptions d'outils et ses résultats entrent dans le prompt et peuvent y glisser des instructions (*tool poisoning*, cf. [Prompt Injection](#aisec-prompt-injection)). N'installer que des serveurs de confiance, limiter leurs droits, confirmer les actions sensibles.

> [!TIP]
> **Voir en pratique** : [MemorIA GCP ▸ Protocoles MCP et A2A](https://tekio.org/memoria-gcp/protocoles-mcp-a2a.html) (transports, authentification, sécurité)
