---
title: Embedding indépendant de la tâche — Word2Vec
subgroup: LLM
subsubgroup: NLP
---

[[P:Word2Vec]]

![CBOW devine le mot à partir des voisins, skip-gram l'inverse.](../../diagrams/nn-word2vec.svg)

CBOW devine le mot à partir des voisins, skip-gram l'inverse. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

Option 2 : apprendre (ou charger) un embedding **indépendant** de la tâche, entraîné une fois pour toutes sur un grand corpus, puis le réutiliser tel quel ([Transfer Learning](#dl-cnn-transfer-learning)).

**Word2Vec** entraîne ce type d'embedding à partir des voisins immédiats de chaque mot (la **fenêtre**, ou window) : **CBOW** prédit le mot à partir de ses voisins, **skip-gram** les voisins à partir du mot — la couche cachée de ce réseau auxiliaire, une fois entraînée, **est** l'embedding : chaque mot y est représenté par son vecteur de poids appris.

**GloVe** et **fastText** sont deux autres embeddings de mots pré-entraînés : GloVe part des comptages de co-occurrences sur tout le corpus ; fastText compose un mot à partir de fragments de caractères, et donne ainsi un vecteur aux mots jamais vus.

:::compare
- **layers.Embedding — spécifique à la tâche** : représentation optimale pour **le** problème posé, mais plus de paramètres à apprendre → entraînement plus lent
- **Word2Vec — indépendant de la tâche** : entraînement très rapide, moins de paramètres pour le RNN en aval — mais représentation potentiellement sous-optimale pour la tâche précise
:::

> [!TIP]
> En pratique : préférer Word2Vec sur un petit corpus (avec ses poids pré-entraînés, en Transfer Learning) — `layers.Embedding` a besoin de beaucoup de données pour apprendre une bonne représentation from scratch.

> [!TIP]
> Pour représenter une phrase ou un document (recherche, RAG), on utilise plutôt des **embeddings de phrases** issus d'un Transformer (ex: sentence-transformers), cf. [Pipeline RAG](#aieng-rag-pipeline).
