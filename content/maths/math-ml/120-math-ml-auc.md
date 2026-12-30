---
title: "AUC : la probabilité de bien ordonner"
notations: true
---

$S^+$ est le score d'un positif tiré au hasard, $S^-$ celui d'un négatif. Modèle : [ROC-AUC](#ml-roc-auc).

![Deux distributions de scores](../../diagrams/math-auc.svg)

::::derivation {start=1}

:::step Décrire la courbe

Au seuil $t$ :

```math
TPR(t) = P(S^+ > t)
\qquad
FPR(t) = P(S^- > t)
```
:::

:::step Écrire l'aire

On avance le long de l'axe horizontal quand le seuil passe sur un score négatif. La hauteur est alors le TPR à ce seuil.
L'aire est donc la moyenne du TPR pris aux scores des négatifs :

```math
AUC = E\big[TPR(S^-)\big]
```
:::

:::step Conclure

```math
AUC = E\big[P(S^+ > S^- \mid S^-)\big] = P(S^+ > S^-)
```
:::

::::

Une AUC de 0,81 veut dire : dans 81 % des paires, le positif reçoit un score plus haut que le négatif. Les égalités
comptent pour une demi-paire.
