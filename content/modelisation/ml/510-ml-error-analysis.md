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

> [!WARNING]
> **Une métrique ne raconte jamais toute l'histoire** — toujours croiser plusieurs métriques (cf. [Choisir sa métrique](#ml-choose-metric)) et regarder les erreurs individuelles, pas seulement un score agrégé.
