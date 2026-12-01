---
title: Self-Attention — Query, Key, Value
subgroup: LLM
subsubgroup: Transformers
---

Le **Self-Attention** permet à chaque token d'une séquence de "regarder" tous les autres tokens pour calculer sa propre représentation, contextualisée par l'ensemble de la phrase.

Intuition (comme un dictionnaire Python, mais en lookup **flou** plutôt qu'exact) : chaque token est projeté en 3 vecteurs — **query** ("qu'est-ce que je cherche ?"), **key** ("qui suis-je ?"), **value** ("quelle information est-ce que j'apporte ?"). La similarité entre une query et toutes les keys détermine combien de chaque value est utilisé dans la sortie.

```math
\text{Attention}(Q,K,V) = \text{softmax}\Big(\dfrac{QK^\top}{\sqrt{d_k}}\Big)V
```

On divise par $\sqrt{d_k}$ (scaling), où $d_k$ est la dimension des queries et des keys **d'une tête** ($d_k = d_{model}/n_{heads}$, cf. [Multi-Head Attention](#dl-transformer-multihead)) : la variance d'un produit scalaire de $d_k$ termes croît comme $d_k$, et de trop grandes valeurs saturent le softmax, ce qui écrase les gradients.

> [!WARNING]
> ⚠️ Le coût de calcul de l'attention croît **quadratiquement** avec la longueur de la séquence (matrice sequence_length × sequence_length) — contrairement au nombre de poids appris ($W_Q, W_K, W_V$), qui n'en dépend **pas**.
