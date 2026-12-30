---
title: Arrêt anticipé (early stopping) & jeu de validation
subgroup: Optimisation
---

[[P:EarlyStopping]]

Utiliser le **test set** pour décider quand arrêter l'entraînement revient à s'en servir pour **optimiser** le modèle — une fuite de données (cf. [Cross-Validation](#ml-cross-validation-concept)). On utilise à la place un sous-ensemble du train set dédié : le **jeu de validation**.

![Perte d'entraînement et de validation](../../diagrams/dl-early-stopping.svg)

### L'algorithme

1. À la fin de chaque époque, mesurer la perte de validation.
2. Si elle bat le meilleur score : garder ce score, sauvegarder les poids, remettre le compteur à 0.
3. Sinon : augmenter le compteur.
4. Quand le compteur atteint la **patience** : arrêter et reprendre les meilleurs poids.

L'entraînement s'arrête quand la loss de validation cesse de s'améliorer d'une epoch à l'autre — mais la loss étant stochastique, il faut tolérer un nombre d'epochs sans amélioration avant de stopper : la **patience**.

> [!WARNING]
> Le K-fold cross-validation reste préférable à un simple holdout, mais est très coûteux en Deep Learning (K entraînements complets) — en pratique, on se contente souvent d'un split train/validation unique.

> [!TIP]
> `restore_best_weights` (cf. [callback Early Stopping](#syn-dl-early-stopping)) restaure à la fin les poids de l'epoch qui avait la **meilleure** loss de validation, pas ceux de la dernière epoch (potentiellement dégradée depuis).
