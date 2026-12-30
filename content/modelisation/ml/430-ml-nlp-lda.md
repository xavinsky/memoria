---
title: LDA (Topic Modeling non supervisé)
subgroup: Modèles
subsubgroup: Texte
notations: true
---

[[P:LatentDirichletAllocation]]

**Latent Dirichlet Allocation** — algorithme **non** supervisé qui découvre des "topics" (thèmes) cachés (latents) dans un corpus de documents, sans labels fournis à l'avance.

Un document = mélange de topics ; un topic = mélange de mots (distribution de type Dirichlet pour les deux).

![Documents, thèmes et mots](../../diagrams/ml-nlp-lda.svg)

### Le modèle

Chaque document a un mélange de thèmes $\theta_d$, chaque thème une loi sur les mots $\varphi_t$. Chaque mot d'un
document est supposé produit ainsi : tirer un thème selon $\theta_d$, puis un mot selon le $\varphi$ de ce thème.
Apprendre, c'est remonter des mots observés vers $\theta$ et $\varphi$.

Les étapes ci-dessous en donnent l'intuition, proche de l'échantillonnage de Gibbs ; scikit-learn estime le modèle par **inférence variationnelle**.

1. Choisir le nombre de topics à détecter (n_components)
2. Assigner aléatoirement chaque mot de chaque document à un topic
3. Pour chaque document : calculer p(topic t | document d) — le "document mixture"
4. Pour chaque topic : calculer p(mot w | topic t) — le "topic mixture"
5. Mettre à jour p(mot w avec topic t) = p(t|d) × p(w|t), répéter sur plusieurs itérations

> [!TIP]
> LDA est un modèle **génératif probabiliste** : chaque document reçoit une distribution sur les topics, utilisable pour explorer un corpus sans labels. L'équivalent par factorisation de matrice est la **NMF**.

> [!WARNING]
> Vectoriser avec `CountVectorizer`, **pas** `TfidfVectorizer` — LDA modélise des **comptages** bruts (loi multinomiale) ; passer du Tf-idf casse cette hypothèse.
