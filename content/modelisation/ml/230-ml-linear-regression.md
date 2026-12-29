---
title: Régression linéaire
subgroup: Modèles
subsubgroup: Modèles linéaires
---

[[P:LinearRegression]]

Prédire un nombre à partir de variables connues, avec une droite (un plan quand il y a plusieurs variables). C'est le
premier modèle à essayer avant d'aller vers plus complexe.

### 1. La forme du modèle

```math
\hat y = \beta_0 + \beta_1 x_1 + \dots + \beta_p x_p = X\beta
```

Obtenir le modèle, c'est trouver les coefficients $\beta$ à partir d'observations dont on connaît la réponse.

### 2. Mesurer l'erreur

![Observations, droite et écarts](../../diagrams/ml-linear-regression.svg)

**Le graphe montre un modèle à une variable** ($p = 1$) : une entrée $x$, une sortie $y$, et deux coefficients,
$\beta_0$ et $\beta_1$. Avec deux variables, la droite devient un plan ; au-delà, un hyperplan, qui ne se dessine plus
mais se calcule de la même façon.

![Deux variables : le modèle est un plan](../../diagrams/ml-linear-regression-2d.svg)

Exemple à deux variables, avec des données inventées : le prix d'un logement selon sa surface et son nombre de pièces.
Chaque coefficient se lit à variable voisine constante : $\beta_1$ est le prix d'une unité de surface en plus, à nombre
de pièces égal.

Chaque observation est à une certaine distance de la droite : l'écart. L'erreur du modèle est la moyenne des écarts au
carré ([MSE](#ml-metrics-regression)), et la meilleure droite est celle qui la rend la plus petite.

### 3. Trouver les coefficients

![Deux façons de trouver la droite](../../diagrams/ml-gradient-descent.svg)

`LinearRegression` calcule directement le minimum. La descente de gradient (`SGDRegressor`, ou un neurone sans
activation) y va par corrections : la pente de la courbe des écarts indique dans quel sens corriger, et de combien.
Ici seule la pente de la droite varie.

#### La descente de gradient : redresser la droite pas à pas

La solution exacte donne la droite d'un coup ; la descente de gradient, elle, avance par étapes. À chacune, on refait
quatre choses :

1. **Mesurer l'écart** de chaque point : $e_i = \hat y_i - y_i$, négatif quand la droite passe sous le point.
2. **Voir dans quel sens tourner.** Chaque point tire la droite vers lui, d'autant plus fort que son écart est grand et
   qu'il est loin du centre. Au départ, à plat, les points de droite sont au-dessus et ceux de gauche en dessous : tous
   demandent de relever la droite à droite.
3. **Résumer ces tractions en un nombre**, le gradient : $g = \frac{2}{n} \sum_i e_i \,(x_i - \bar x)$. Négatif, la
   pente doit monter ; positif, elle doit descendre.
4. **Corriger** la pente : $\beta_1 \leftarrow \beta_1 - \alpha \, g$, avec ici $\alpha = 0,033$.

![La droite à chaque étape](../../diagrams/ml-gradient-steps.svg)

Plus la droite est proche du but, plus le gradient est petit, et plus la correction l'est aussi : ici chaque pas comble
la moitié du chemin restant. La constante $\beta_0$ se corrige de la même façon, avec la moyenne des écarts ; elle est
déjà juste dans cet exemple.

![Les deux algorithmes](../../diagrams/ml-linear-algorithm.svg)

La formule de la solution exacte est détaillée dans [Régression linéaire (OLS)](#math-regression-ols-theorie-fermee).

:::compare
- **Avantages** : rapide à entraîner, coefficients directement interprétables (effet de chaque feature, toutes choses égales par ailleurs), bon baseline avant un modèle plus complexe
- **Limites** : suppose une relation linéaire entre features et target ; aucune non-linéarité captée sans feature engineering manuel ; sensible aux outliers et à la multicolinéarité (cf. [VIF](#syn-regression-vif))
:::

> [!TIP]
> Pour classer au lieu de prédire un nombre : [Régression logistique](#ml-logistic-regression). Pour lire un modèle
> entraîné (coefficients, p-values, R²) : [Lire ses résultats](#ml-read-results).
