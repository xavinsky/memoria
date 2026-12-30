---
title: SimpleRNN, LSTM, GRU — vanishing gradient dans le temps
subgroup: Modèles de base
subsubgroup: RNN
notations: true
---

[[P:SimpleRNN]] · [[P:LSTM]] · [[P:GRU]]

![La boucle : la cellule se relit au pas de temps suivant.](../../diagrams/nn-rnn.svg)

La boucle : la cellule se relit au pas de temps suivant. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

Un RNN simple souffre du vanishing gradient (cf. [Forward & Backward Propagation](#dl-backpropagation)) **à travers le temps** : en rétropropageant depuis le dernier pas de temps, le gradient s'atténue à mesure qu'il remonte vers les premiers pas de temps → mémoire courte, difficulté à apprendre des dépendances lointaines dans la séquence.

### Pourquoi la mémoire s'efface

Le gradient qui remonte de l'instant $T$ à l'instant 1 est un produit de $T - 1$ facteurs :

```math
\frac{\partial h_T}{\partial h_1} = \prod_{t=2}^{T} W_h \, \tanh'(\cdot)
```

Si chaque facteur vaut environ 0,5, il reste $0{,}5^{20} \approx 10^{-6}$ au bout de 20 pas.

### La cellule LSTM

![Une cellule LSTM](../../diagrams/dl-lstm.svg)

```math
f_t = \sigma(W_f [h_{t-1}, x_t] + b_f) \qquad i_t = \sigma(W_i [h_{t-1}, x_t] + b_i) \qquad o_t = \sigma(W_o [h_{t-1}, x_t] + b_o)
```

```math
\tilde c_t = \tanh(W_c [h_{t-1}, x_t] + b_c)
\qquad
c_t = f_t \odot c_{t-1} + i_t \odot \tilde c_t
\qquad
h_t = o_t \odot \tanh(c_t)
```

$[h_{t-1}, x_t]$ met les deux vecteurs bout à bout. Chaque porte est un nombre entre 0 et 1. Quand $f_t \approx 1$ et
$i_t \approx 0$, la mémoire et son gradient traversent le temps intacts.

Le **GRU** fusionne mémoire et état, avec deux portes au lieu de trois :

```math
h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde h_t
```

| Couche, 32 unités, 3 variables | Jeux de poids | Paramètres (Keras) |
|---|---|---|
| SimpleRNN | 1 | 1 152 |
| GRU | 3 | 3 552 (avec un second biais, `reset_after=True`) |
| LSTM | 4 | 4 608 |

:::compare
- **SimpleRNN** : le plus simple et le plus rapide à entraîner, mais mémoire courte (vanishing gradient marqué)
- **LSTM (Long Short-Term Memory)** : introduit pour corriger le vanishing gradient — plus de paramètres, mémoire plus longue
- **GRU (Gated Recurrent Unit)** : variante plus légère du LSTM (moins de paramètres) — entraînement plus rapide, potentiellement moins de données nécessaires
:::

> [!TIP]
> **Seq2Seq** : un encodeur lit la séquence d'entrée, un décodeur produit la séquence de sortie (traduction, résumé). Faire passer toute l'entrée par un seul vecteur limite les longues phrases : c'est ce qui a motivé l'[attention](#dl-transformer-attention).

> [!TIP]
> `activation='tanh'` est le choix par défaut (quasi systématique) pour une couche récurrente — sa sortie bornée entre −1 et 1 empêche l'état caché d'exploser au fil de la récurrence (ce que ReLU ne garantit pas), elle est centrée sur 0, et sa dérivée monte jusqu'à 1 (contre 0,25 pour sigmoid). tanh sature quand même : contre le vanishing gradient, ce sont les portes du LSTM/GRU qui agissent.
