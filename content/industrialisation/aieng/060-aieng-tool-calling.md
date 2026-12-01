---
title: Tool Calling (Function Calling)
subgroup: Agents
---

Le **Tool Calling** permet à un LLM de traduire une requête en langage naturel en appel à **une fonction** précise, avec les bons arguments — ex: "les matchs joués en Italie dans les années 80-90" → `get_matches(country="Italy", start_year=1980, end_year=1999)`.

1. Décrire la fonction au LLM (nom, description, paramètres attendus — schéma JSON)
2. Envoyer cette description + la requête utilisateur au LLM
3. Le LLM renvoie le nom de la fonction à appeler **et** les arguments extraits du langage naturel

> [!WARNING]
> ⚠️ Le LLM n'**exécute pas** la fonction lui-même — il se contente d'identifier **quelle** fonction appeler et avec **quels** arguments. C'est votre code qui appelle réellement la fonction avec ces arguments.

> [!TIP]
> 👉 Écrire le schéma JSON à la main (cf. [Syntaxes](#syn-aieng-tool-calling)) ou le laisser être déduit automatiquement des type hints + docstring d'une fonction Python (ex: décorateur `@tool` de LangChain) revient au même pour le LLM — la seconde option évite juste de dupliquer l'information. Plus le schéma est précis (docstring détaillé, valeurs énumérées pour un paramètre catégoriel), plus les arguments extraits sont fiables. Pour exposer cet outil de façon **réutilisable** par n'importe quel agent plutôt que de le recoder à chaque intégration, cf. [MCP](#aieng-mcp).

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ Service client](https://tekio.org/exemplia/service-client.html) (appel d'outils avec actions validées par le code) · [AmeliorIA ▸ Outils et agents](https://tekio.org/amelioria/outils-agents.html) (méthode et exemple)
