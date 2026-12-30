---
title: Data Drift vs Concept Drift
subgroup: Supervision & Maintenance en Production
notations: true
---

Un modèle en prod peut se dégrader sans aucun bug de code ni changement de son propre comportement — parce que le **monde** qu'il observe a changé. Deux phénomènes distincts, souvent confondus :

![Les deux dérives](../../diagrams/infra-drift-types.svg)

:::compare
- **Data Drift** : la distribution des **features** en entrée change dans le temps (ex: nouveaux profils d'utilisateurs, saisonnalité, nouvelle source de données) — le modèle reste valide en théorie, mais s'applique à des données différentes de celles vues à l'entraînement
- **Concept Drift** : la relation entre features et cible change (la fonction P(y|X) apprise par le modèle n'est plus la bonne) — même distribution d'entrée, mais le modèle devient **faux** car le phénomène réel qu'il modélise a changé (ex: comportement d'achat après un choc économique)
:::

> [!WARNING]
> Les deux se détectent différemment : le Data Drift se surveille en comparant les distributions des features entre entraînement et prod (ex: test de Kolmogorov-Smirnov) ; le Concept Drift demande d'observer la performance **réelle** du modèle dans le temps — donc d'avoir accès aux vrais labels, souvent en différé.

### Mesurer une dérive des entrées

Le **PSI** (*Population Stability Index*) compare, classe par classe, la part observée en production $a_i$ à la part
attendue $e_i$ de l'entraînement :

```math
PSI = \sum_i (a_i - e_i)\, \ln \frac{a_i}{e_i}
```

| Tranche d'âge | Entraînement | Production | Terme |
|---|---|---|---|
| moins de 30 ans | 25 % | 15 % | 0,051 |
| 30 à 50 ans | 50 % | 45 % | 0,005 |
| plus de 50 ans | 25 % | 40 % | 0,071 |

Le PSI vaut 0,13. Les repères d'usage, qui ne sont pas des lois : sous 0,1 stable, au-delà de 0,25 dérive nette.

Le test de **Kolmogorov-Smirnov** prend le plus grand écart entre les deux fonctions de répartition. Sur de très gros
volumes il signale des écarts minuscules : juger aussi la **taille** de l'écart.

1. Figer une référence : les données d'entraînement ou un mois sain.
2. Comparer chaque semaine les features et les prédictions.
3. Sur alerte, vérifier d'abord la chaîne de données (unité, colonne vide, code).
4. Mesurer la performance dès que les vrais labels arrivent, et ré-entraîner si elle baisse.

> [!TIP]
> Notion générale, valable pour tout modèle ML — cf. [Monitorer un LLM en prod](#mlops-llm-monitoring) (page MLOps) pour le cas particulier des LLM (hallucinations, LLM-as-a-judge).
