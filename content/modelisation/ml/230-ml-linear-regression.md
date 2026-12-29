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

#### Les notations

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $n$ | | le nombre d'observations (les lignes du tableau de données) |
| $p$ | | le nombre de variables |
| $x$ | | une variable connue, par exemple la surface ; $x_1, x_2$ quand il y en a plusieurs |
| $x_i$ | x indice i | la valeur de $x$ pour l'observation numéro $i$ |
| $\bar x$ | x barre | la moyenne des $x$ |
| $X$ | grand X | le tableau de toutes les variables : $n$ lignes, et $p + 1$ colonnes avec la colonne de 1 |
| $y$ | | la vraie valeur, celle qu'on veut apprendre à prédire (le prix) |
| $\hat y$ | y chapeau | la valeur prédite par le modèle |
| $e_i$ | | l'écart de l'observation $i$ : $\hat y_i - y_i$ |
| $\beta_0$ | bêta zéro | la constante, ou ordonnée à l'origine : la valeur prédite quand les variables valent 0 |
| $\beta_1$ | bêta un | le coefficient de $x_1$ : la pente, quand il n'y a qu'une variable |
| $\beta$ | bêta | tous les coefficients réunis, de $\beta_0$ à $\beta_p$ |
| $g$ | | le gradient : dans quel sens et à quel point l'erreur change quand on modifie un coefficient |
| $\alpha$ | alpha | le taux d'apprentissage : la longueur du pas à chaque correction |
| $X^\top$ | X transposé | $X$ dont les lignes deviennent les colonnes |
| $(X^\top X)^{-1}$ | | l'inverse de la matrice $X^\top X$, l'équivalent de « diviser par » pour un tableau |

### 2. Mesurer l'erreur

![Observations, droite et écarts](../../diagrams/ml-linear-regression.svg)

Chaque observation est à une certaine distance de la droite : l'écart. L'erreur du modèle est la moyenne des écarts au
carré ([MSE](#ml-metrics-regression)), et la meilleure droite est celle qui la rend la plus petite.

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
