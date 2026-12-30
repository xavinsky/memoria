---
title: Feature Store — Feast, Hopsworks
---

Un **Feature Store** centralise les features (colonnes calculées) utilisées pour entraîner un modèle, pour garantir que **l'entraînement** et le **serving** (inférence en prod) utilisent **exactement** le même calcul de feature.

![Un calcul, deux usages](../../diagrams/ops-feature-store.svg)

**Exemple** de décalage : à l'entraînement, « montant moyen des 30 derniers jours » est calculé sur des journées
entières ; en production, sur les 30 × 24 heures précédentes. Les valeurs diffèrent, le modèle se dégrade sans erreur.

**Jointure à date** (*point-in-time*) : pour chaque exemple d'entraînement, on reprend la valeur que la feature avait
**à l'instant de la prédiction**, jamais une valeur calculée plus tard ([fuite de données](#ml-data-leakage-concept)).

> [!WARNING]
> Sans feature store, un décalage entre le code de calcul de feature utilisé à l'entraînement et celui utilisé en prod (le **training-serving skew**) est un piège classique : le modèle performe bien en test, mal en prod, sans bug de code évident.

:::compare
- **Offline store** : historique complet des features, optimisé pour constituer un dataset d'entraînement
- **Online store** : accès à faible latence aux features les plus récentes, pour l'inférence temps réel en prod
:::

:::compare
- **Feast** : open-source — orchestre offline store + online store en réutilisant l'infra déjà en place (ex: BigQuery/Redis)
- **Hopsworks** : plateforme MLOps plus complète incluant un feature store managé et des pipelines de calcul de features
:::
