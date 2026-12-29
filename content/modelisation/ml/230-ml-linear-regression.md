---
title: Régression linéaire
subgroup: Modèles
subsubgroup: Modèles linéaires
notations: true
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

Chaque observation est à une certaine distance de la droite : l'écart. Pour juger une droite, il faut résumer tous les
écarts en un seul nombre. **Cette page prend en exemple** la moyenne des écarts au carré
([MSE](#ml-metrics-regression)) : la meilleure droite est alors celle qui la rend la plus petite (méthode des *moindres
carrés*).

> [!NOTE]
> La MSE est le choix le plus courant, pas une obligation. Le carré fait peser lourd les grands écarts, donc les points
> aberrants. On peut choisir une autre [fonction de perte](#ml-loss-functions), comme la MAE (écarts en valeur absolue)
> ou Huber (carré pour les petits écarts, valeur absolue pour les grands) : la meilleure droite n'est alors plus la
> même, le gradient change, et la formule de la solution exacte ne s'applique plus.

**Le graphe montre un modèle à une variable** ($p = 1$) : une entrée $x$, une sortie $y$, et deux coefficients,
$\beta_0$ et $\beta_1$. Avec deux variables, la droite devient un plan ; au-delà, un hyperplan, qui ne se dessine plus
mais se calcule de la même façon.

![Deux variables : le modèle est un plan](../../diagrams/ml-linear-regression-2d.svg)

Exemple à deux variables, avec des données inventées : le prix d'un logement selon sa surface et son nombre de pièces.
Chaque coefficient se lit à variable voisine constante : $\beta_1$ est le prix d'une unité de surface en plus, à nombre
de pièces égal.

### 3. Trouver les coefficients : la descente de gradient

On part d'une droite quelconque, et on la redresse pas à pas. À chaque étape, on refait quatre choses :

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

![La courbe des écarts, descendue étape par étape](../../diagrams/ml-gradient-descent.svg)

Vu du côté de l'erreur, chaque correction est un pas vers le fond d'une courbe en forme de bol : la pente de cette
courbe, le gradient, indique dans quel sens avancer, et de combien. Ici seule la pente de la droite varie.
`SGDRegressor`, ou un neurone sans activation, procèdent ainsi.

> [!NOTE]
> **Ce qui est simplifié ici** : chaque correction utilise tous les points à la fois, alors que `SGDRegressor` corrige
> après chaque observation (descente *stochastique*) et applique par défaut une
> [régularisation](#ml-regularization) L2 ; le départ à 0 et la valeur de $\alpha$ sont choisis pour l'exemple.

#### L'algorithme

![L'algorithme de la descente de gradient](../../diagrams/ml-linear-algorithm.svg)

### 4. Sans descente de gradient : la solution exacte

Pour la régression linéaire, les maths donnent aussi la meilleure droite **directement**, en un seul calcul, sans
départ, sans étapes et sans taux d'apprentissage. C'est ce que fait `LinearRegression`.

![L'algorithme de la solution exacte](../../diagrams/ml-linear-exact.svg)

La démonstration de la formule est dans [Régression linéaire (OLS)](#math-regression-ols-theorie-fermee). La descente de
gradient reste utile quand les lignes ou les variables sont trop nombreuses pour ce calcul, ou quand les données
arrivent par lots.

:::compare
- **Avantages** : rapide à entraîner, coefficients directement interprétables (effet de chaque feature, toutes choses égales par ailleurs), bon baseline avant un modèle plus complexe
- **Limites** : suppose une relation linéaire entre features et target ; aucune non-linéarité captée sans feature engineering manuel ; sensible aux outliers et à la multicolinéarité (cf. [VIF](#syn-regression-vif))
:::

> [!TIP]
> Pour classer au lieu de prédire un nombre : [Régression logistique](#ml-logistic-regression). Pour lire un modèle
> entraîné (coefficients, p-values, R²) : [Lire ses résultats](#ml-read-results).
