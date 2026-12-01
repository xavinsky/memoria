---
title: DBSCAN & HDBSCAN — clustering par densité
subgroup: Modèles
subsubgroup: Clustering & anomalies
---

[[NP:DBSCAN]] · [[NP:HDBSCAN]]

Un cluster est une **zone dense** de points, séparée des autres par des zones vides. Pas de nombre de clusters à fixer.

:::compare
- **Point central** : au moins `min_samples` points (lui compris) à une distance `eps`
- **Point frontière** : à moins de `eps` d'un point central, sans l'être lui-même
- **Bruit** : ni l'un ni l'autre, étiqueté `-1`
:::

| | [K-Means](#ml-kmeans) | DBSCAN |
|---|---|---|
| Nombre de clusters | fixé à l'avance | déduit des données |
| Forme | à peu près sphérique | quelconque |
| Points isolés | rattachés à un cluster | déclarés bruit |
| Densités très différentes | possible | difficile : un seul `eps` |

> [!TIP]
> **HDBSCAN** explore toutes les échelles de densité : plus d'`eps` à régler, et des clusters de densités différentes.

> [!WARNING]
> Fondé sur des distances : [mettre à l'échelle](#ml-scaling-choice) les variables avant.
