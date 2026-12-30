---
title: Vector Databases & recherche avancée — hybride, reranking
subgroup: RAG
notations: true
---

Plusieurs **Vector Database** existent pour stocker et interroger des embeddings (cf. [Pipeline RAG](#aieng-rag-pipeline)) — le choix dépend surtout du volume de données et du besoin ou non d'auto-hébergement.

:::compare
- **Chroma** : open-source, léger, facile à lancer en local — bon point de départ / prototypage
- **Qdrant** : open-source, auto-hébergeable ou managé — pensé pour la production à plus grande échelle, filtres riches sur les métadonnées
- **Pinecone** : SaaS entièrement managé — pas d'infra à gérer, mais dépendance à un service tiers payant
- **pgvector** : extension de PostgreSQL — le choix simple quand les données y sont déjà
- **Milvus**, **Weaviate** : autres bases open-source ; **FAISS** est une bibliothèque d'index, pas une base
:::

![Recherche hybride et reranking](../../diagrams/ai-hybrid-search.svg)

La seule **similarity search** (cf. [Pipeline RAG](#aieng-rag-pipeline)) a une limite : elle rate parfois un document pertinent qui partage peu de vocabulaire avec la question (recherche purement sémantique). Deux techniques la complètent :

:::compare
- **Recherche hybride (hybrid search)** : combine la recherche sémantique (embeddings) **et** la recherche lexicale classique (mots-clés, ex: BM25) — récupère plus large avant de filtrer ; les deux listes se fusionnent souvent par **RRF** (*Reciprocal Rank Fusion* : chaque document reçoit la somme des 1/(k + rang), k ≈ 60)
- **Reranking** : un second modèle, plus coûteux mais plus précis, re-classe les documents déjà récupérés (souvent trop nombreux/bruts) pour ne garder que les meilleurs avant de les injecter dans le prompt
:::

### BM25, la recherche par mots

```math
\text{score}(q, d) = \sum_{t \in q} idf(t)\, \frac{f_{t,d}\,(k_1 + 1)}{f_{t,d} + k_1 \big(1 - b + b \frac{|d|}{\text{avgdl}}\big)}
```

$f_{t,d}$ est le nombre d'occurrences du mot $t$ dans le document, $|d|$ sa longueur, avgdl la longueur moyenne. Un mot
rare compte plus ($idf$), le répéter rapporte de moins en moins ($k_1$, souvent 1,2 à 2), et un document long est
pénalisé ($b$, souvent 0,75). BM25 retrouve les références exactes (« erreur E-4012 ») que les embeddings confondent.

### Fusionner : RRF sur un exemple

| Document | Rang sémantique | Rang lexical | Score ($k = 60$) |
|---|---|---|---|
| A | 1 | 5 | $1/61 + 1/65 = 0{,}0318$ |
| B | 3 | 2 | $1/63 + 1/62 = 0{,}0320$ |

B passe devant : être bien classé **partout** vaut mieux qu'être premier une fois.

### Pourquoi deux modèles

L'embedding encode la question et le passage **séparément**, une fois pour toutes : rapide. Le **reranker**
(*cross-encoder*) lit les deux **ensemble** : plus juste, mais à refaire pour chaque paire, donc réservé à quelques
dizaines de candidats.

> [!TIP]
> Pattern courant : récupérer large (ex: top 50) avec une recherche hybride rapide, puis reranker pour ne garder que le top 5-10 réellement injecté dans le prompt — compromis rappel/précision/coût.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ RAG ▸ fonctionnement](https://tekio.org/exemplia/rag-fonctionnement.html) (dense et BM25 fusionnés dans Qdrant) · [MemorIA GCP ▸ RAG](https://tekio.org/memoria-gcp/rag.html) (recherche vectorielle gérée)
