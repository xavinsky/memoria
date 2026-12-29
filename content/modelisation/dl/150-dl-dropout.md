---
title: Dropout
subgroup: Régularisation
---

[[P:Dropout]]

![Les neurones éteints changent à chaque itération ; tous servent à la prédiction.](../../diagrams/nn-dropout.svg)

Les neurones éteints changent à chaque itération ; tous servent à la prédiction. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

À **chaque** itération d'entraînement, le Dropout "tue" (=0) aléatoirement l'activité d'une fraction des neurones d'une couche — ces neurones ne participent pas à la prédiction ni à la mise à jour des poids pour cette itération.

Empêche un neurone de se sur-spécialiser sur un pattern particulier de l'input — force le réseau à répartir l'information sur plusieurs neurones, donc à mieux généraliser.

> [!TIP]
> Le Dropout n'est actif que **pendant** l'entraînement, jamais lors de `.predict()`/`.evaluate()` — et il n'ajoute lui non plus aucun paramètre entraînable (`rate` = pourcentage de neurones tués, ex: 0.2).

> [!TIP]
> Rien à corriger à la prédiction : Keras applique le **dropout inversé**, les activations conservées sont multipliées par 1/(1−rate) pendant l'entraînement.
