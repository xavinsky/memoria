---
title: Architecture — Positional Encoding, blocs, masquage
subgroup: LLM
subsubgroup: Transformers
notations: true
---

Un token perd son ordre dans la séquence dès qu'on le traite en parallèle (contrairement à un RNN) — le **Positional Encoding** (appris, ou construit via des sinusoïdes) est donc **additionné** à l'embedding de chaque token pour réintroduire l'information de position.

![Schéma simplifié : une position par token.](../../diagrams/nn-transformer.svg)

Schéma simplifié : une position par token. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

> [!TIP]
> La plupart des LLM utilisent plutôt **RoPE** (*Rotary Position Embedding*) : rien n'est ajouté à l'embedding, les vecteurs Q et K sont **tournés** d'un angle qui dépend de la position.

Encodeur **et** décodeur sont des piles de blocs **identiques** en structure (poids différents, input_dim = output_dim à chaque bloc). Chaque bloc combine : Self-Attention (multi-têtes) → **skip connection** (n'apprend que la différence par rapport à l'entrée, cf. logique résiduelle) + normalisation → Feed-Forward Network (mélange les features **d'un même** token, ajoute de la non-linéarité).

![Un bloc Transformer](../../diagrams/dl-transformer-block.svg)

Dans un bloc, avec la normalisation placée avant chaque sous-couche :

```math
x' = x + \text{Attention}(\text{Norm}(x))
\qquad
y = x' + \text{FFN}(\text{Norm}(x'))
```

Le Feed-Forward est un petit réseau à deux couches, appliqué à chaque token avec les mêmes poids :
$\text{FFN}(x) = W_2\, f(W_1 x + b_1) + b_2$, la couche cachée étant souvent 4 fois plus large que $d_{model}$.

L'encodage de position d'origine, par sinusoïdes, pour la position $pos$ et la dimension $i$ :

```math
PE_{pos,\,2i} = \sin\Big(\frac{pos}{10000^{2i/d_{model}}}\Big)
\qquad
PE_{pos,\,2i+1} = \cos\Big(\frac{pos}{10000^{2i/d_{model}}}\Big)
```

> [!TIP]
> L'article d'origine normalise après chaque sous-couche (*post-norm*) ; la plupart des LLM normalisent **avant** (*pre-norm*), souvent avec **RMSNorm**, ce qui stabilise l'entraînement des réseaux profonds.

:::compare
- **Self-Attention (encodeur)** : chaque token regarde **tous** les tokens de la séquence, y compris ceux qui suivent
- **Masked Self-Attention (décodeur)** : chaque token ne regarde que les tokens **précédents** (les suivants sont masqués à $-\infty$ avant le softmax) — indispensable pour ne pas "tricher" en s'entraînant à prédire le futur
- **Cross-Attention (décodeur)** : la query vient du décodeur, mais les keys/values viennent de la sortie de **l'encodeur** — c'est ce qui relie les deux blocs
:::

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Extension de contexte](https://tekio.org/amelioria/extension-contexte.html) (méthodes qui s'appuient sur RoPE)
