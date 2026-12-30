---
title: Métriques de classification
subgroup: Métriques
notations: true
---

**Matrice de confusion** — croise prédictions et réalité : TP (positif bien prédit), TN (négatif bien prédit), FP (faux positif : prédit positif à tort), FN (faux négatif : prédit négatif à tort). Base de toutes les métriques ci-dessous.

![Matrice de confusion](../../diagrams/ml-confusion-matrix.svg)

| Métrique | Sur cet exemple |
|---|---|
| Accuracy | $(40 + 920) / 1000 = 0{,}96$ |
| Recall | $40 / 50 = 0{,}80$ |
| Precision | $40 / 70 = 0{,}57$ |
| F1 | $2 \times 0{,}57 \times 0{,}80 / (0{,}57 + 0{,}80) = 0{,}67$ |

Une accuracy de 0,96 paraît excellente, alors que répondre toujours « négatif » donnerait déjà 0,95.

**Accuracy** — proportion de prédictions correctes, toutes classes confondues : trompeuse sur un dataset déséquilibré (un modèle qui prédit toujours la classe majoritaire peut avoir une accuracy élevée sans rien détecter) ; à réserver aux classes équilibrées.

```math
accuracy = \dfrac{TP+TN}{TP+TN+FP+FN}
```

**Recall** — capacité à détecter les occurrences réelles d'une classe : à privilégier quand rater un positif coûte cher (ex: fraude, maladie) ; augmente quand on baisse le seuil de décision (cf. [Precision-Recall Tradeoff](#syn-ml-precision-recall-tradeoff), page Syntaxes).

```math
recall = \dfrac{TP}{TP+FN}
```

**Precision** — fiabilité d'une prédiction positive : à privilégier quand une fausse alerte coûte cher (ex: publicité ciblée, sécurité alimentaire) ; augmente quand on monte le seuil de décision.

```math
precision = \dfrac{TP}{TP+FP}
```

**F1 score** — moyenne harmonique de precision et recall : combine les deux en une seule métrique, utile pour comparer des modèles entre eux quand aucune des deux n'est clairement prioritaire.

```math
F_1 = 2\cdot\dfrac{precision \times recall}{precision + recall}
```

**Plus de deux classes** — precision, recall et F1 se calculent classe par classe puis se moyennent (`average=`, et les lignes de `classification_report`) :

:::compare
- **macro** : moyenne simple des classes ; une classe rare compte autant qu'une classe fréquente (c'est le F1 suivi par le [tri de tickets d'ExemplIA](https://tekio.org/exemplia/tri-tickets.html))
- **weighted** : moyenne pondérée par l'effectif de chaque classe
- **micro** : TP, FP et FN cumulés sur toutes les classes ; en classification à une seule étiquette, égale à l'accuracy
:::

> [!TIP]
> Implémentation Sklearn de chacune, matrice de confusion et `classification_report` (cf. page Syntaxes ▸ [Métriques de classification](#syn-ml-metrics-classification)).
