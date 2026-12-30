---
title: "Softmax : de k scores à k probabilités"
notations: true
---

```math
\hat p_c = \frac{e^{z_c}}{\sum_{j=1}^{k} e^{z_j}}
```

$z_c$ est le score de la classe $c$. L'exponentielle rend chaque terme positif et la division impose une somme de 1.
Modèles : [Stratégies multiclasse](#ml-multiclass-strategies).

### Deux classes : c'est la sigmoïde

On divise le numérateur et le dénominateur par $e^{z_1}$ :

```math
\hat p_1 = \frac{e^{z_1}}{e^{z_1} + e^{z_2}} = \frac{1}{1 + e^{-(z_1 - z_2)}} = \sigma(z_1 - z_2)
```

Seule la **différence** des scores compte : ajouter une même constante à tous les $z_c$ ne change aucune probabilité.

### La perte et son gradient

On pénalise la probabilité donnée à la vraie classe $c$ (*cross-entropy*) :

```math
L = -\log \hat p_c = -z_c + \log \sum_j e^{z_j}
```

En dérivant par rapport au score de la classe $j$ :

```math
\frac{\partial L}{\partial z_j} = \hat p_j - \mathbb{1}_{j=c}
```

$\mathbb{1}_{j=c}$ vaut 1 pour la vraie classe et 0 pour les autres. Le gradient est donc **probabilité prédite moins
probabilité voulue**, la même forme que pour la [Log Loss](#math-regression-log-loss-derivation).
