---
title: Choisir sa métrique
subgroup: Métriques
notations: true
---

> [!TIP]
> Cette carte aide à **choisir** — cliquer sur le nom d'une métrique renvoie à sa définition et sa formule (ci-dessous).

**Régression** — target continue

:::compare
- **[MSE / RMSE](#ml-metrics-regression)** : les grosses erreurs doivent être pénalisées plus que proportionnellement (ex: essai clinique)
- **[MAE](#ml-metrics-regression)** : chaque erreur pénalisée proportionnellement à sa taille (ex: prévision météo)
- **[Max Error](#ml-metrics-regression)** : borner l'erreur la plus grave (ex: sécurité)
- **[R²](#ml-metrics-regression)** : comparer des modèles/datasets entre eux, indépendamment de l'unité
:::

**Classification** — target catégorielle

:::compare
- **[Accuracy](#ml-metrics-classification)** : classes équilibrées, aucune classe prioritaire
- **[Recall](#ml-metrics-classification)** : coût élevé à rater un positif (faux négatif)
- **[Precision](#ml-metrics-classification)** : coût élevé à une fausse alerte (faux positif)
- **[F1](#ml-metrics-classification)** : compromis global entre precision et recall
- **[ROC-AUC](#ml-roc-auc)** : robustesse générale, indépendante du seuil
:::

![Deux distributions de scores et un seuil](../../diagrams/ml-threshold.svg)

Choisir le seuil par le coût : si rater une fraude coûte 100 et une fausse alerte 5, le modèle étant
[bien calibré](#ml-calibration), le seuil qui minimise le coût attendu est $5 / (5 + 100) \approx 0{,}05$, loin de 0,5
([démonstration](#math-ml-seuil)).

**Compromis precision/recall** — les deux évoluent en sens inverse selon le seuil de décision (0.5 par défaut) : baisser le seuil augmente le recall (plus de points classés positifs) mais fait baisser la precision, et inversement (cf. [Precision-Recall Tradeoff](#syn-ml-precision-recall-tradeoff), page Syntaxes, pour l'implémentation).
