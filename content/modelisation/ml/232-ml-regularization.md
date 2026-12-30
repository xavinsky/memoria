---
title: Régularisation — Ridge, Lasso, ElasticNet
subgroup: Modèles
subsubgroup: Modèles linéaires
notations: true
---

[[P:Ridge]] · [[P:Lasso]] · [[P:ElasticNet]]

Un modèle qui a trop de liberté colle au bruit des données d'entraînement ([overfitting](#ml-bias-variance)). La
régularisation lui fait **payer la taille de ses coefficients** : il n'en garde de grands que s'ils réduisent vraiment
l'erreur.

```math
\underbrace{Loss(\beta)}_{\text{coller aux données}} \;+\; \alpha \times \underbrace{Penalty(\beta)}_{\text{rester sobre}}
```

$\alpha$ règle le compromis : à 0, aucune pénalité ; très grand, tous les coefficients sont écrasés.

### Les trois pénalités

| Modèle | Pénalité | Effet |
|---|---|---|
| **Ridge** (L2) | $\alpha \sum_j \beta_j^2$ | rétrécit les coefficients, sans les annuler |
| **Lasso** (L1) | $\alpha \sum_j \lvert\beta_j\rvert$ | annule des coefficients : il sélectionne les variables |
| **ElasticNet** | $\alpha \big(\lambda \sum_j \lvert\beta_j\rvert + (1-\lambda) \sum_j \beta_j^2\big)$ | les deux, dosés par $\lambda$ |

### Pourquoi le Lasso annule des coefficients

![Contraintes en disque et en losange](../../diagrams/ml-regularization-geometry.svg)

Pénaliser revient à obliger les coefficients à rester dans une zone autour de 0. La solution est le premier point de la
zone atteint par les lignes de même erreur. Le losange a des **coins sur les axes** : le contact s'y fait souvent, et un
coefficient vaut alors exactement 0. Le disque n'a pas de coin.

![Coefficients en fonction de alpha](../../diagrams/ml-regularization-paths.svg)

### Un exemple à la main

Une variable, sans constante : $x = (-2,-1,0,1,2)$ et $y = (-4,-3,1,2,4)$. On a $\sum x_i y_i = 21$ et
$\sum x_i^2 = 10$.

| Modèle | Coefficient | Avec $\alpha = 5$ |
|---|---|---|
| sans pénalité | $\dfrac{\sum x_i y_i}{\sum x_i^2}$ | 2,1 |
| Ridge | $\dfrac{\sum x_i y_i}{\sum x_i^2 + \alpha}$ | $21/15 = 1{,}4$ |
| Lasso | $\dfrac{\sum x_i y_i - \alpha/2}{\sum x_i^2}$, ramené à 0 s'il change de signe | $18{,}5/10 = 1{,}85$ ; nul dès $\alpha = 42$ |

Ces formules sont démontrées dans [Ridge et Lasso](#math-ml-regularisation).

> [!WARNING]
> La constante $\beta_0$ n'est **jamais** régularisée. Il faut mettre les variables à la même échelle avant
> ([Feature Scaling](#syn-ml-scaling)), sinon la pénalité frappe plus fort les variables exprimées en petites unités.

> [!WARNING]
> **`LogisticRegression` régularise par défaut** (L2, `C=1.0`, avec C = 1/α). `LinearRegression` n'a aucune pénalité.
> Scikit-learn divise l'erreur du Lasso par $2n$ : son `alpha` n'a pas la même échelle que ci-dessus.

> [!TIP]
> **Choisir** : Ridge quand toutes les variables comptent un peu ; Lasso pour en écarter et rester lisible ; ElasticNet
> quand des variables sont corrélées entre elles. $\alpha$ se choisit par [validation croisée](#ml-cross-validation-concept).
