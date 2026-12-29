---
title: SimpleRNN, LSTM, GRU — vanishing gradient dans le temps
subgroup: Modèles de base
subsubgroup: RNN
---

[[P:SimpleRNN]] · [[P:LSTM]] · [[P:GRU]]

![La boucle : la cellule se relit au pas de temps suivant.](../../diagrams/nn-rnn.svg)

La boucle : la cellule se relit au pas de temps suivant. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

Un RNN simple souffre du vanishing gradient (cf. [Forward & Backward Propagation](#dl-backpropagation)) **à travers le temps** : en rétropropageant depuis le dernier pas de temps, le gradient s'atténue à mesure qu'il remonte vers les premiers pas de temps → mémoire courte, difficulté à apprendre des dépendances lointaines dans la séquence.

:::compare
- **SimpleRNN** : le plus simple et le plus rapide à entraîner, mais mémoire courte (vanishing gradient marqué)
- **LSTM (Long Short-Term Memory)** : introduit pour corriger le vanishing gradient — plus de paramètres, mémoire plus longue
- **GRU (Gated Recurrent Unit)** : variante plus légère du LSTM (moins de paramètres) — entraînement plus rapide, potentiellement moins de données nécessaires
:::

> [!TIP]
> **Seq2Seq** : un encodeur lit la séquence d'entrée, un décodeur produit la séquence de sortie (traduction, résumé). Faire passer toute l'entrée par un seul vecteur limite les longues phrases : c'est ce qui a motivé l'[attention](#dl-transformer-attention).

> [!TIP]
> `activation='tanh'` est le choix par défaut (quasi systématique) pour une couche récurrente — sa sortie bornée entre −1 et 1 empêche l'état caché d'exploser au fil de la récurrence (ce que ReLU ne garantit pas), elle est centrée sur 0, et sa dérivée monte jusqu'à 1 (contre 0,25 pour sigmoid). tanh sature quand même : contre le vanishing gradient, ce sont les portes du LSTM/GRU qui agissent.
