---
title: Descente de gradient
subgroup: Entraînement (fit)
notations: true
---

Descend itérativement la Loss Function en suivant la pente inverse de son gradient.

1. Initialiser aléatoirement le(s) paramètre(s), ex: $\beta_0 = 0$
2. Calculer la dérivée (le gradient) de la Loss à ce point
3. Avancer dans la direction **opposée** au gradient, proportionnellement à un **learning rate** η
4. Répéter jusqu'à un critère d'arrêt

```math
\beta^{(k+1)} = \beta^{(k)} - \eta \nabla L(\beta^{(k)})
```

η (eta) = learning rate. La taille d'un pas vaut η × le gradient : grande là où la pente est forte, elle rétrécit près du minimum, où le gradient s'annule. Le coût de calcul d'un pas reste le même.

![Trois taux d'apprentissage](../../diagrams/ml-learning-rate.svg)

### Exemple

$L(\beta) = (\beta - 3)^2$, de gradient $2(\beta - 3)$, avec $\beta = 0$ et $\eta = 0{,}1$ :

| Pas | Gradient | Nouveau $\beta$ |
|---|---|---|
| 1 | −6 | 0,6 |
| 2 | −4,8 | 1,08 |
| 3 | −3,84 | 1,464 |

Chaque pas réduit l'écart à 3 de 20 %. Pourquoi aller à l'opposé du gradient, et quand cela converge :
[démonstration](#math-ml-gradient).

:::compare
- **η petit** : convergence stable mais lente — le nombre maximum d'itérations peut être atteint avant le minimum
- **η grand** : convergence rapide — risque de ne jamais converger
:::

> [!TIP]
> **Minimum local vs global** — un minimum local minimise la Loss au **voisinage** d'un point, sans être forcément le minimum absolu (global) sur tout le domaine ; si la fonction n'est pas convexe, la descente peut y rester bloquée selon le point de départ (une Loss convexe comme la SSR de l'OLS n'a qu'un seul minimum, donc ce risque n'existe pas pour elle).

> [!TIP]
> Toujours scaler les features (cf. [Feature Scaling](#syn-ml-scaling)) : la descente de gradient converge plus vite quand les features sont à la même échelle.

**Critères d'arrêt** : minimum step size (ex: 0.001) ou nombre maximum d'epochs (ex: 1000).

> [!TIP]
> Même principe qu'en Deep Learning (cf. [Early Stopping & jeu de validation](#dl-early-stopping)) : la loss du **train** set décroît toujours, mais celle d'un jeu de **validation** dédié (jamais le test set) finit par remonter (overfitting) — s'arrêter dès cette remontée, avec de la patience si la loss est bruitée (mini-batch/SGD).

```math
\nabla SSR(\beta) = -2X^T(y-\hat y)
```

Gradient vectoriel de la Sum of Squared Residuals pour l'OLS — simple et rapide à calculer, ce qui rend la descente de gradient très efficace pour l'OLS.
