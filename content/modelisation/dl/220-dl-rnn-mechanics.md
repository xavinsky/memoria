---
title: Sous le capot d'une couche RNN
subgroup: Modèles de base
subsubgroup: RNN
notations: true
---

Une couche RNN traite les observations d'une séquence **une à la fois**, dans l'ordre temporel, en maintenant un **état interne** (hidden state) $h$ qui résume ce qu'elle a vu jusque-là.

```math
h^{(t)} = f_W\big(h^{(t-1)},\ x^{(t)}\big)
```

![Un RNN déroulé](../../diagrams/dl-rnn-unrolled.svg)

Pour une couche simple, la fonction $f_W$ est :

```math
h^{(t)} = \tanh\big(W_h\, h^{(t-1)} + W_x\, x^{(t)} + b\big)
```

$W_h$ agit sur la mémoire, $W_x$ sur l'entrée. Avec un seul neurone, $W_h = 0{,}5$, $W_x = 1$, $b = 0$ et les entrées
$(1, 0, -1)$ :

| $t$ | calcul | $h^{(t)}$ |
|---|---|---|
| 1 | $\tanh(0{,}5 \times 0 + 1)$ | 0,762 |
| 2 | $\tanh(0{,}5 \times 0{,}762 + 0)$ | 0,363 |
| 3 | $\tanh(0{,}5 \times 0{,}363 - 1)$ | −0,674 |

1. Initialiser l'état interne $h_0$ (vecteur nul)
2. À chaque pas de temps $t$ : combiner l'état précédent $h^{(t-1)}$ et l'observation courante $x^{(t)}$ via les **mêmes** poids $W$ pour produire le nouvel état $h^{(t)}$
3. Répéter jusqu'au dernier pas de temps de la séquence

Les mêmes poids $W$ sont réutilisés à **chaque** pas de temps (contrairement à un réseau Dense où chaque couche a ses propres poids) — c'est ce partage qui permet à un RNN de traiter des séquences de longueur arbitraire avec un nombre de paramètres **fixe**.

```math
n_{param} = n_h(n_h + n_x + 1)
```

Il vient de $W_h$ ($n_h \times n_h$), $W_x$ ($n_h \times n_x$) et $b$ ($n_h$). Avec 32 unités et 3 variables :
$32 \times 36 = 1\,152$ paramètres.

$n_h$ = nombre d'unités de la couche (taille de l'état interne), $n_x$ = nombre de features par pas de temps — indépendant de la longueur de la séquence.
