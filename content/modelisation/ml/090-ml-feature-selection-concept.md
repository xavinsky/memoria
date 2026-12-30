---
title: Sélection de variables (feature selection) — pourquoi
subgroup: Data Preparation
---

**Garbage in → garbage out** ; **curse of dimensionality** (plus de features nécessite exponentiellement plus de données pour généraliser) ; un modèle plus simple est plus interprétable et plus rapide.

| Famille | Principe | Exemple |
|---|---|---|
| **Filtre** | noter chaque variable sans modèle | corrélation, `SelectKBest` |
| **Enveloppe** (*wrapper*) | entraîner avec différents sous-ensembles | `RFE` retire la moins utile, puis recommence |
| **Intégrée** | le modèle sélectionne en apprenant | [Lasso](#ml-regularization), arbres |

Permutation importance : mélanger une colonne et mesurer la chute du score. Aucune chute, la variable ne sert pas à ce
modèle.

> [!TIP]
> **Multicolinéarité multivariée** : cf. VIF (Variance Inflation Factor, page Syntaxes) — détecte les redondances qu'une simple matrice de corrélation (limitée aux paires) ne voit pas.
