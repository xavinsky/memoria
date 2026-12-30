---
title: Rééquilibrage des classes (balancing) — pourquoi
subgroup: Data Preparation
notations: true
---

Une classe sous-représentée est mal apprise par le modèle — le seuil à partir duquel cela gêne dépend du volume et du coût des erreurs (un 70/30 est souvent sans difficulté).

Avant de rééchantillonner, essayer les deux remèdes qui laissent les données intactes : **`class_weight="balanced"`** (l'erreur sur la classe rare pèse plus) et le **réglage du seuil de décision** (cf. [Métriques de classification](#ml-metrics-classification)).

:::compare
- **Oversampling** : augmenter le nombre d'observations de la classe minoritaire (par duplication, ou génération synthétique via SMOTE, cf. ci-dessous)
- **Undersampling** : sous-échantillonner (retirer des observations de) la classe majoritaire
:::

**SMOTE** (Synthetic Minority Oversampling Technique) — au lieu de dupliquer des points existants (qui n'ajoute aucune information nouvelle), génère de nouveaux points synthétiques de la classe minoritaire par interpolation : pour chaque point minoritaire, prend un de ses plus proches voisins (de la même classe) et crée un nouveau point sur le segment qui les relie.

![SMOTE](../../diagrams/ml-smote.svg)

Le point synthétique est tiré sur le segment entre un point $x$ et son voisin $v$ :

```math
x_{new} = x + \lambda\, (v - x)
\qquad
\lambda \in [0, 1]
```

$\lambda$ est tiré au hasard. Avec $x = (2, 3)$, $v = (4, 4)$ et $\lambda = 0{,}5$, le nouveau point est $(3 ; 3{,}5)$.

> [!WARNING]
> **Où appliquer le balancing** : seulement sur le train set, après le split — jamais sur le test set qui doit rester représentatif du monde réel. En cross-validation, mettre SMOTE dans un **`imblearn.pipeline.Pipeline`** pour qu'il ne s'applique qu'aux folds d'entraînement.
