---
title: Mise à l'échelle (scaling) — quel scaler choisir
subgroup: Data Preparation
notations: true
---

Nécessaire pour tout modèle basé sur une distance ou un gradient (KNN, SVM, régression régularisée, réseaux de neurones) — inutile pour les modèles à base d'arbres (Random Forest, etc.), invariants à l'échelle des features.

:::compare
- **StandardScaler** : choix par défaut — distribution à peu près symétrique, pas d'outliers extrêmes. Sensible aux outliers : une valeur extrême déforme la moyenne et l'écart-type utilisés.
- **MinMaxScaler** : features déjà bornées (ex: pixels 0-255), ou modèle qui a besoin d'un intervalle fixe [0,1]. Ne réduit **pas** l'effet des outliers — un seul point extrême écrase toute la plage pour les autres valeurs.
- **RobustScaler** : présence d'outliers qu'on ne veut pas (ou ne peut pas) retirer avant de modéliser — médiane/IQR au lieu de moyenne/écart-type, donc peu sensible aux valeurs extrêmes.
:::

### Les trois formules

```math
x_{std} = \frac{x - \bar x}{s}
\qquad
x_{minmax} = \frac{x - x_{min}}{x_{max} - x_{min}}
\qquad
x_{robust} = \frac{x - \text{médiane}}{Q_3 - Q_1}
```

$\bar x$ est la moyenne, $s$ l'écart-type, $Q_1$ et $Q_3$ le premier et le troisième quartile.

![Les trois scalers sur une colonne avec une valeur extrême](../../diagrams/ml-scaling.svg)

Sur cette colonne : moyenne 22 et écart-type 39, médiane 3 et $Q_3 - Q_1 = 2$.

> [!WARNING]
> **Données creuses (sparse)** : centrer ou décaler les valeurs détruit les zéros (`MinMaxScaler` refuse une matrice creuse). Utiliser **`MaxAbsScaler`**, ou `StandardScaler(with_mean=False)`.

> [!TIP]
> **Repère rapide** : outliers significatifs → RobustScaler ; sinon StandardScaler par défaut ; MinMaxScaler seulement si un intervalle borné [0,1] est spécifiquement requis (cf. [Feature Scaling](#syn-ml-scaling), page Syntaxes, pour la syntaxe).
