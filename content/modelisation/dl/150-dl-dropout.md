---
title: Dropout
subgroup: Régularisation
---

[[P:Dropout]]

![Les neurones éteints changent à chaque itération ; tous servent à la prédiction.](../../diagrams/nn-dropout.svg)

Les neurones éteints changent à chaque itération ; tous servent à la prédiction. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

À **chaque** itération d'entraînement, le Dropout "tue" (=0) aléatoirement l'activité d'une fraction des neurones d'une couche — ces neurones ne participent pas à la prédiction ni à la mise à jour des poids pour cette itération.

### Ce qui se passe à chaque itération

1. Pour chaque neurone de la couche, tirer un masque : 0 avec la probabilité $r$ (`rate`), 1 sinon.
2. Multiplier les sorties par le masque, puis diviser par $1 - r$.
3. Faire l'aller et le retour avec ce réseau amputé.

La division conserve la **moyenne** : une sortie $a$ vaut $a/(1-r)$ avec la probabilité $1-r$ et 0 sinon, soit $a$ en
moyenne. Avec $r = 0{,}2$, une sortie conservée de 4 devient 5.

Empêche un neurone de se sur-spécialiser sur un pattern particulier de l'input — force le réseau à répartir l'information sur plusieurs neurones, donc à mieux généraliser.

> [!TIP]
> Le Dropout n'est actif que **pendant** l'entraînement, jamais lors de `.predict()`/`.evaluate()` — et il n'ajoute lui non plus aucun paramètre entraînable (`rate` = pourcentage de neurones tués, ex: 0.2).

> [!TIP]
> Rien à corriger à la prédiction : Keras applique le **dropout inversé**, les activations conservées sont multipliées par 1/(1−rate) pendant l'entraînement.
