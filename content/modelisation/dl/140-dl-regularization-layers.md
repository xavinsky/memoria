---
title: Régularisation par couche — L1/L2, kernel/bias/activity
subgroup: Régularisation
notations: true
---

[[P:regularizers.L1]] · [[P:regularizers.L2]]

Même principe que Ridge/Lasso (cf. [Régularisation](#ml-regularization)) : la Loss régularisée pénalise la magnitude de θ, pondérée par α.

```math
Loss_{reg} = Loss + \alpha\sum_i|\theta_i| \ \ (L1) \qquad Loss_{reg} = Loss + \alpha\sum_i\theta_i^2 \ \ (L2)
```

$\theta_i$ désigne un poids, $\alpha$ la force de la pénalité.

### Pourquoi L2 s'appelle aussi *weight decay*

La pénalité $\alpha \theta^2$ ajoute $2\alpha\theta$ au gradient $g$. La mise à jour devient :

```math
\theta \leftarrow \theta - \eta\,(g + 2\alpha\theta) = (1 - 2\eta\alpha)\,\theta - \eta\, g
```

À chaque étape, le poids est d'abord **rétréci** d'un facteur constant, puis corrigé par les données. Avec
$\eta = 0{,}1$ et $\alpha = 0{,}01$, il perd 0,2 % par mise à jour.

Nouveau par rapport à Sklearn : la régularisation se définit **couche par couche**, et on choisit **quelle** partie de la couche pénaliser.

:::compare
- **kernel_regularizer — les poids W** : équivalent direct de Ridge/Lasso — garde les poids petits (L2) ou en pousse certains à 0 (L1) ; le meilleur choix pour démarrer
- **bias_regularizer — les biais b** : garde les biais petits — rarement utilisé
- **activity_regularizer — la sortie f(W·X+b)** : rend la sortie de la couche sparse (peu de neurones "actifs") — utile pour les autoencoders, moins pour la régression/classification classique
:::

> [!TIP]
> La régularisation n'ajoute **aucun** paramètre entraînable au modèle — α est un hyperparamètre fixé à l'avance, pas appris (vérifiable avec `model.summary()`, cf. page Syntaxes).
