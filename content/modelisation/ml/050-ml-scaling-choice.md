---
title: Mise à l'échelle (scaling) — quel scaler choisir
subgroup: Data Preparation
---

Nécessaire pour tout modèle basé sur une distance ou un gradient (KNN, SVM, régression régularisée, réseaux de neurones) — inutile pour les modèles à base d'arbres (Random Forest, etc.), invariants à l'échelle des features.

:::compare
- **StandardScaler** : choix par défaut — distribution à peu près symétrique, pas d'outliers extrêmes. Sensible aux outliers : une valeur extrême déforme la moyenne et l'écart-type utilisés.
- **MinMaxScaler** : features déjà bornées (ex: pixels 0-255), ou modèle qui a besoin d'un intervalle fixe [0,1]. Ne réduit **pas** l'effet des outliers — un seul point extrême écrase toute la plage pour les autres valeurs.
- **RobustScaler** : présence d'outliers qu'on ne veut pas (ou ne peut pas) retirer avant de modéliser — médiane/IQR au lieu de moyenne/écart-type, donc peu sensible aux valeurs extrêmes.
:::

> [!WARNING]
> **Données creuses (sparse)** : centrer ou décaler les valeurs détruit les zéros (`MinMaxScaler` refuse une matrice creuse). Utiliser **`MaxAbsScaler`**, ou `StandardScaler(with_mean=False)`.

> [!TIP]
> **Repère rapide** : outliers significatifs → RobustScaler ; sinon StandardScaler par défaut ; MinMaxScaler seulement si un intervalle borné [0,1] est spécifiquement requis (cf. [Feature Scaling](#syn-ml-scaling), page Syntaxes, pour la syntaxe).
