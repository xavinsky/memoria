---
title: Analyse des erreurs
subgroup: Test
---

Processus itératif pour repérer des schémas récurrents dans les erreurs du modèle, au-delà d'un score global unique.

:::compare
- **Sous-groupes de données** : certains sous-groupes sont-ils moins bien prédits que d'autres ?
- **Classes** : une classe est-elle systématiquement moins bien identifiée ?
- **Erreurs extrêmes** : quelques erreurs énormes tirent-elles le score global vers le bas ?
:::

**Exemple** : une accuracy de 0,90 sur 1 000 clients peut cacher ceci.

| Sous-groupe | Effectif | Accuracy |
|---|---|---|
| Anciens clients | 900 | 0,94 |
| Nouveaux clients | 100 | 0,54 |

1. Lister les lignes mal prédites, les plus grosses erreurs d'abord.
2. Les regrouper : classe, segment, plage de valeurs.
3. Comparer le score de chaque groupe au score global.
4. Agir sur le groupe le plus coûteux : données, variables, modèle.

> [!WARNING]
> **Une métrique ne raconte jamais toute l'histoire** — toujours croiser plusieurs métriques (cf. [Choisir sa métrique](#ml-choose-metric)) et regarder les erreurs individuelles, pas seulement un score agrégé.
