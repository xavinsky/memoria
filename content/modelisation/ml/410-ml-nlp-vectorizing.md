---
title: Vectorisation (bag-of-words, TF-IDF, n-grams)
subgroup: Modèles
subsubgroup: Texte
notations: true
---

[[P:CountVectorizer]] · [[P:TfidfVectorizer]]

**Vectorizing** — convertir du texte préprocessé en représentation numérique, seule forme exploitable par un modèle ML.

**Bag-of-Words (BoW)** — compte les occurrences de chaque mot du vocabulaire dans chaque document ; chaque mot devient une feature (une colonne).

:::compare
- **Ne capture pas la longueur du document** : un mot répété 5 fois dans un texte long pèse autant qu'un mot répété 5 fois dans un texte court → la normalisation du Tf-idf corrige ça
- **Ne capture pas le contexte/ordre** : "j'aime les acteurs mais pas le film" et "j'aime le film mais pas les acteurs" ont **exactement** la même représentation BoW → N-grams corrige ça
:::

```math
TF_{x,d} = \dfrac{\text{occurrences de } x \text{ dans } d}{\text{nombre total de mots de } d}
```

**Term Frequency (tf)** — fréquence relative d'un mot x dans un document d : c'est la définition « manuelle ». `TfidfVectorizer` prend le comptage brut comme tf, puis normalise chaque ligne (norme L2) : c'est cette normalisation qui neutralise la longueur du document.

```math
w_{x,d} = \underbrace{tf_{x,d}}_{\text{tf}} \times \underbrace{\left[\log\!\left(\dfrac{N+1}{df_x+1}\right)+1\right]}_{\text{idf}}
```

**Tf-idf** — pondère tf par l'**inverse document frequency (idf)** : un mot rare dans le corpus (petit $df_x$, ex: "concussion") pèse plus lourd qu'un mot omniprésent (grand $df_x$, ex: "football" dans un journal sportif) — l'idée étant qu'un mot présent partout n'aide pas à distinguer les documents entre eux.

$N$ est le nombre de documents et $df_x$ le nombre de documents qui contiennent $x$.

### Exemple

![Matrice TF-IDF](../../diagrams/ml-nlp-tfidf.svg)

1. Compter les mots de chaque document.
2. Multiplier chaque compte par l'idf du mot : « le » est dans les 3 documents, $\ln(4/4) + 1 = 1$ ; « chien » dans un
   seul, $\ln(4/2) + 1 = 1{,}69$.
3. Diviser chaque ligne par sa longueur, $\sqrt{\sum w^2}$.

**N-grams** — au lieu de compter des mots isolés (unigrams), compter des séquences de n mots consécutifs (bigrams n=2, trigrams n=3...) — restaure une partie du contexte perdu par le BoW/Tf-idf.

> [!TIP]
> **Contrôler la taille du vocabulaire** (curse of dimensionality, cf. [Feature Selection](#ml-feature-selection-concept)) : `min_df`/`max_df` retirent les mots trop rares/trop fréquents, `max_features` garde les k mots les plus fréquents, `ngram_range` fixe la longueur des séquences capturées (cf. [syntaxe exacte](#syn-ml-nlp-vectorizer)).
