---
title: Pipeline RAG — Embedding, Vector Database, Retrieval
subgroup: RAG
---

1. **Indexation** (une fois) : découper les documents en chunks **avec** un léger chevauchement (pour ne pas perdre le contexte à une frontière de coupe), calculer leur **embedding** (cf. [Embedding](#dl-nlp-word-representation)) et les stocker dans une **Vector Database** (ex: Chroma) avec leurs métadonnées (texte original, source, date...)
2. **Embed** la question posée, **avec le même** modèle d'embedding que celui utilisé pour les documents
3. **Similarity search** : chercher dans la vector database les documents dont l'embedding est le plus proche de celui de la question — la **Cosine Similarity** (angle entre les deux vecteurs) est la plus utilisée pour du RAG, devant les distances euclidienne/Manhattan (cf. [KNN](#ml-knn))
4. **Génération** : concaténer les documents retrouvés + la question dans le prompt, et le passer au LLM

> [!TIP]
> 👉 "Retrieval-Augmented Generation" = Information Retrieval (étapes 1-3) + Text Generation (étape 4) — le LLM ne génère qu'**après** avoir reçu le contexte pertinent.

> [!TIP]
> 👉 **À grande échelle**, la recherche passe par un index approché (**ANN** : HNSW, IVF), bien plus rapide qu'une comparaison à tous les vecteurs, au prix de quelques voisins manqués. Avec des embeddings normalisés, cosinus, produit scalaire et distance euclidienne donnent le même classement (cf. [Similarité cosinus](#algebre-produit-scalaire)).

> [!TIP]
> 👉 **Taille des chunks** : trop petits, ils perdent le contexte ; trop grands, ils noient l'information. **Évaluer** séparément la recherche (rappel : le bon passage est-il dans les k retrouvés ?) et la réponse (fidèle aux passages, pertinente) : cf. [Évaluer un RAG](#aieng-rag-evaluation).

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ RAG ▸ fonctionnement](https://tekio.org/exemplia/rag-fonctionnement.html) (recherche hybride, reclassement, droits d'accès, citations) · [MemorIA GCP ▸ RAG](https://tekio.org/memoria-gcp/rag.html) (la version Google Cloud)
