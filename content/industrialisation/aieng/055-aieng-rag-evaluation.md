---
title: Évaluer un RAG — retrouver, puis répondre
subgroup: RAG
notations: true
---

Un RAG échoue à deux endroits différents : le bon passage n'est **pas retrouvé**, ou la réponse n'est **pas fidèle** aux passages. Les mesurer séparément dit quoi corriger.

![Les deux points de mesure](../../diagrams/ai-rag-eval.svg)

| Mesure | Question posée | Se calcule |
|---|---|---|
| **Rappel à k** | le passage attendu est-il parmi les k retrouvés ? | par code |
| **MRR** | à quel rang arrive le premier passage utile ? | par code |
| **Fidélité** | chaque affirmation est-elle appuyée par un passage ? | LLM juge |
| **Pertinence** | la réponse traite-t-elle la question ? | LLM juge |
| **Refus justifié** | dit-il « je ne sais pas » quand la base n'a pas la réponse ? | jeu de questions sans réponse |

```math
\text{MRR} = \dfrac{1}{|Q|}\sum_{q \in Q} \dfrac{1}{\text{rang}_q}
```

**Mean Reciprocal Rank** — moyenne, sur les questions, de l'inverse du rang du premier passage utile (0 s'il n'est pas retrouvé).

**Exemple** : quatre questions, le passage attendu sort aux rangs 1, 3, absent, 2. Le rappel à 3 vaut 3/4 = 0,75 et le
MRR $(1 + 1/3 + 0 + 1/2)/4 = 0{,}46$.

| Constat | Où chercher |
|---|---|
| Rappel faible | découpage, modèle d'embedding, recherche hybride, k |
| Rappel bon, MRR faible | reranker |
| Recherche bonne, réponse infidèle | prompt, modèle, taille du contexte |

1. Constituer un jeu de questions avec, pour chacune, le passage attendu et la réponse attendue
2. Mesurer la **recherche** seule ; ne régler la génération qu'ensuite
3. Rejouer le jeu à chaque changement de découpage, d'embeddings, de reranker ou de modèle

> [!WARNING]
> Un **LLM juge** se vérifie : comparer ses notes à des notes humaines sur un échantillon avant de s'y fier. [Ragas](https://docs.ragas.io/) fournit des métriques de ce type.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ RAG](https://tekio.org/exemplia/rag.html) (jeu de test et évaluation) · [AmeliorIA ▸ RAG](https://tekio.org/amelioria/rag.html) (rappel et exactitude mesurés)
