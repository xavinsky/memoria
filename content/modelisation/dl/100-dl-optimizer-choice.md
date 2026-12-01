---
title: Choisir un optimizer — Momentum, AdaGrad, RMSProp, Adam
subgroup: Optimisation
---

[[P:SGD]] · [[P:RMSprop]] · [[P:Adagrad]] · [[P:Adam]]

Une [descente de gradient](#ml-gradient-descent) simple ne suffit pas en Deep Learning : la Loss est beaucoup plus complexe (non convexe), et l'optimizer est surtout freiné par les **points selles** et les plateaux, où le gradient est presque nul.

:::compare
- **Momentum** : ajoute de l'inertie au déplacement — accumule les gradients précédents pour continuer sur sa lancée et franchir les minima locaux peu profonds
- **AdaGrad** : learning rate adaptatif **par** paramètre — priorise les poids peu souvent mis à jour
- **RMSProp** : ajoute une décroissance (decay) — seuls les gradients récents comptent vraiment
- **Adam** : combine Momentum + RMSProp — le choix par défaut pour démarrer
- **AdamW** : Adam avec un **weight decay découplé** du gradient — l'optimizer par défaut pour entraîner ou fine-tuner un Transformer
:::

> [!TIP]
> 👉 **Learning rate schedule** : le learning rate varie pendant l'entraînement — souvent une montée progressive (**warmup**) puis une décroissance en **cosinus**.

> [!TIP]
> 👉 En pratique : commencer avec `optimizer='adam'` (cf. [Compiler & entraîner](#syn-dl-compile-fit)) avant d'explorer les autres.

> [!TIP]
> 💡 Le string `'adam'` utilise ses hyperparamètres par défaut — pour personnaliser le `learning_rate` (ou tout autre réglage), passer une **instance** de l'optimizer plutôt qu'un string (`optimizers.Adam(learning_rate=0.01)`, cf. page Syntaxes).
