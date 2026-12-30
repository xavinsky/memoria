---
title: Agents LLM — de répondeur à exécutant
subgroup: Agents
---

Un **Agent LLM** utilise un LLM pour **prendre des actions** vers un objectif — pas seulement répondre à une question, mais raisonner et utiliser des outils pour l'atteindre.

![La boucle](../../diagrams/ai-agent-loop.svg)

```math
\text{Observe} \rightarrow \text{Think} \rightarrow \text{Act} \rightarrow \text{Repeat}
```

:::compare
- **LLM = cerveau** : raisonne, décide de la prochaine action
- **Tools = mains** : exécutent des actions concrètes ([Tool Calling](#aieng-tool-calling)) — chercher sur le web, réserver, exécuter du code...
- **Memory = contexte dans le temps** : historique de la conversation/des actions passées, éventuellement une base de connaissances (RAG)
:::

### La boucle en code

```
messages = [système, demande]
for étape in range(MAX_ÉTAPES):          # toujours une limite
    réponse = llm(messages, outils)
    if not réponse.appels_outils:
        return réponse.texte             # terminé
    for appel in réponse.appels_outils:
        résultat = exécuter(appel)       # validation, droits, confirmation
        messages += [appel, résultat]    # l'observation revient dans le contexte
raise TropDÉtapes
```

**Workflow ou agent** : si les étapes sont connues d'avance, les écrire dans le code est moins cher, plus rapide et
testable. L'agent se justifie quand l'ordre des actions dépend de ce qu'on découvre.

Un **Multi-Agent System** répartit une tâche complexe entre plusieurs agents spécialisés (ex: un agent "recherche", un agent "résumé", un agent "rédaction") qui collaborent — permet la spécialisation, le parallélisme, et de découper un objectif en sous-tâches plus simples.

> [!TIP]
> En pratique (LangChain/LangGraph) : `create_agent(model, tools)` construit l'agent, `.invoke()`/`.stream()` l'exécute, un `checkpointer` lui donne une mémoire persistante par conversation (`thread_id`), et un `system_prompt` oriente son comportement — cf. page Syntaxes ▸ LangGraph — construire un agent. **LlamaIndex** est une alternative/complément à LangChain, plutôt orientée indexation/retrieval (RAG) mais propose aussi ses propres design patterns d'agents autonomes.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Workflow d'agents](https://tekio.org/exemplia/workflow-agents.html) (workflow déterministe contre orchestrateur) · [AmeliorIA ▸ Outils et agents](https://tekio.org/amelioria/outils-agents.html) (méthode et exemple) · [MemorIA GCP ▸ Construire un agent](https://tekio.org/memoria-gcp/construire-un-agent.html) (ADK et offre Google)
