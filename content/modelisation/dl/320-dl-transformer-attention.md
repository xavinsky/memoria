---
title: Self-Attention — Query, Key, Value
subgroup: LLM
subsubgroup: Transformers
notations: true
---

Le **Self-Attention** permet à chaque token d'une séquence de "regarder" tous les autres tokens pour calculer sa propre représentation, contextualisée par l'ensemble de la phrase.

Intuition (comme un dictionnaire Python, mais en lookup **flou** plutôt qu'exact) : chaque token est projeté en 3 vecteurs — **query** ("qu'est-ce que je cherche ?"), **key** ("qui suis-je ?"), **value** ("quelle information est-ce que j'apporte ?"). La similarité entre une query et toutes les keys détermine combien de chaque value est utilisé dans la sortie.

```math
\text{Attention}(Q,K,V) = \text{softmax}\Big(\dfrac{QK^\top}{\sqrt{d_k}}\Big)V
```

On divise par $\sqrt{d_k}$ (scaling), où $d_k$ est la dimension des queries et des keys **d'une tête** ($d_k = d_{model}/n_{heads}$, cf. [Multi-Head Attention](#dl-transformer-multihead)) : la variance d'un produit scalaire de $d_k$ termes croît comme $d_k$, et de trop grandes valeurs saturent le softmax, ce qui écrase les gradients.

Chaque token $x_i$ donne ses trois vecteurs par multiplication : $q_i = x_i W_Q$, $k_i = x_i W_K$, $v_i = x_i W_V$.

### L'algorithme

1. Comparer la query de chaque token aux keys de tous : $q_i \cdot k_j$.
2. Diviser par $\sqrt{d_k}$.
3. Appliquer un softmax à chaque ligne : des poids positifs de somme 1.
4. La sortie du token est la somme des values, pondérée par ces poids.

### Exemple

Trois tokens, avec $q = k = v$ : « le » $(1,0)$, « chat » $(0,1)$, « dort » $(1,1)$.

![Matrice des poids d'attention](../../diagrams/dl-attention.svg)

Pour « le » : les scores sont $(1 ; 0 ; 1)$, divisés par $\sqrt2$, et le softmax donne $(0{,}40 ; 0{,}20 ; 0{,}40)$. Sa
sortie vaut $0{,}40\,(1,0) + 0{,}20\,(0,1) + 0{,}40\,(1,1) = (0{,}80 ; 0{,}60)$.

Pourquoi $\sqrt{d_k}$ : [démonstration](#math-dl-attention).

> [!WARNING]
> Le coût de calcul de l'attention croît **quadratiquement** avec la longueur de la séquence (matrice sequence_length × sequence_length) — contrairement au nombre de poids appris ($W_Q, W_K, W_V$), qui n'en dépend **pas**.
