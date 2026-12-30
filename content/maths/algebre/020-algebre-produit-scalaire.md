---
title: Produit scalaire, normes & similarité cosinus
notations: true
---

```math
a \cdot b = \sum_i a_i b_i = \|a\|\,\|b\|\,\cos\theta
```

**Produit scalaire** (`a @ b`) — grand et positif quand deux vecteurs vont dans le même sens, nul quand ils sont orthogonaux. C'est l'opération de base d'un neurone et de l'[attention](#dl-transformer-attention).

![L’angle entre deux vecteurs](../../diagrams/algebre-dot.svg)

Avec $a = (3, 4)$ et $b = (4, 3)$ : $a \cdot b = 12 + 12 = 24$, les deux normes valent 5, le cosinus $24/25 = 0{,}96$.

```math
\|a\|_2 = \sqrt{\sum_i a_i^2} \qquad \|a\|_1 = \sum_i |a_i|
```

**Normes** (`np.linalg.norm(a)`, `ord=1` pour L1) — longueur d'un vecteur : L2 (euclidienne, celle de Ridge) et L1 (somme des valeurs absolues, celle de Lasso, cf. [Régularisation](#ml-regularization)).

```math
\cos(a,b) = \dfrac{a \cdot b}{\|a\|\,\|b\|}
```

**Similarité cosinus** — compare les directions sans tenir compte des longueurs : 1 même direction, 0 orthogonaux, −1 opposés. Métrique usuelle entre [embeddings](#dl-nlp-word-representation).

> [!TIP]
> Avec des vecteurs **normalisés** (norme 1), le cosinus est le produit scalaire, et $\|a-b\|^2 = 2 - 2\cos(a,b)$ : cosinus, produit scalaire et distance euclidienne donnent le même classement des voisins (cf. [Pipeline RAG](#aieng-rag-pipeline)).
