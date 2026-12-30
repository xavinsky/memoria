---
title: ROC-AUC
subgroup: Métriques
notations: true
---

**Courbe ROC** — trace le compromis TPR (recall) vs FPR pour **tous** les seuils de décision possibles, pas un seul comme Accuracy/Precision/Recall/F1.

```math
TPR = recall = \dfrac{TP}{TP+FN} \qquad FPR = \dfrac{FP}{FP+TN}
```

![Une courbe ROC](../../diagrams/ml-roc-curve.svg)

### Comment la courbe se construit

1. Classer les cas du score le plus haut au plus bas.
2. Baisser le seuil d'un cas à la fois.
3. Un vrai positif fait monter d'un cran, un négatif fait avancer vers la droite.

Ici, avec 4 positifs (scores 0,9 ; 0,8 ; 0,6 ; 0,4) et 4 négatifs (0,7 ; 0,5 ; 0,3 ; 0,1), l'aire vaut 0,81. C'est aussi
la part des paires (positif, négatif) bien ordonnées : 13 sur 16 ([démonstration](#math-ml-auc)).

**AUC (Area Under Curve)** — aire sous la courbe ROC, ∈ [0,1] (0.5 = aléatoire, 1 = parfait) : mesure la capacité du modèle à distinguer les deux classes sur tous les seuils à la fois, sans dépendre d'un seuil choisi ; bonne métrique générale pour comparer des modèles entre eux.

**PR-AUC (Average Precision)** — aire sous la courbe precision-recall : à préférer à l'AUC-ROC sur un dataset **fortement** déséquilibré (l'AUC-ROC reste optimiste, le grand nombre de vrais négatifs écrasant le FPR ; la PR-AUC se concentre sur la classe positive rare).

> [!TIP]
> Implémentation Sklearn (`roc_curve`, `roc_auc_score`, `average_precision_score`) — cf. page Syntaxes ▸ [ROC-AUC](#syn-ml-roc-auc).
