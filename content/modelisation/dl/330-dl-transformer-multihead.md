---
title: Multi-Head Attention
subgroup: LLM
subsubgroup: Transformers
notations: true
---

[[P:MultiHeadAttention]]

Le **Multi-Head Attention** exécute **plusieurs** mécanismes d'attention en parallèle (des "têtes"), chacune sur une portion de l'espace d'embedding — chaque tête peut ainsi se spécialiser sur un aspect différent (ex: relations sémantiques vs syntaxiques).

```math
d_{head} = d_{model} / n_{heads}
```

```math
\text{MultiHead}(X) = \text{Concat}(\text{tête}_1, \dots, \text{tête}_h)\, W_O
\qquad
\text{tête}_i = \text{Attention}(XW_Q^i,\, XW_K^i,\, XW_V^i)
```

1. Projeter chaque token en $h$ jeux de query, key, value, de taille $d_{head}$.
2. Calculer l'attention dans chaque tête, indépendamment.
3. Mettre les sorties bout à bout.
4. Les mélanger par la matrice $W_O$.

Ex: $d_{model}=512$ avec 8 têtes → chaque tête traite des vecteurs de taille 64. Les sorties des têtes sont concaténées puis repassées dans une couche linéaire — même dimension de sortie ($d_{model}$) qu'avec une seule tête, mais le modèle apprend mieux.
