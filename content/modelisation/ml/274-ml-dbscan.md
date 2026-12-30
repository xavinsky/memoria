---
title: DBSCAN & HDBSCAN — clustering par densité
subgroup: Modèles
subsubgroup: Clustering & anomalies
---

[[NP:DBSCAN]] · [[NP:HDBSCAN]]

Un groupe est une **zone dense** de points, séparée des autres par du vide. Le nombre de groupes n'est pas fixé, et les
points isolés sont déclarés **bruit**.

![Points centraux, frontière et bruit](../../diagrams/ml-dbscan.svg)

:::compare
- **Point central** : au moins `min_samples` points (lui compris) à une distance `eps`
- **Point frontière** : à moins de `eps` d'un point central, sans l'être lui-même
- **Bruit** : ni l'un ni l'autre, étiqueté `-1`
:::

### L'algorithme

1. Repérer tous les points centraux.
2. Prendre un point central sans groupe : il en ouvre un.
3. Y ajouter ses voisins ; ceux qui sont centraux ajoutent à leur tour les leurs, de proche en proche.
4. Recommencer avec le prochain point central sans groupe.
5. Les points restés seuls sont du bruit.

| | [K-means](#ml-kmeans) | DBSCAN |
|---|---|---|
| Nombre de groupes | fixé à l'avance | déduit des données |
| Forme | à peu près sphérique | quelconque |
| Points isolés | rattachés à un groupe | déclarés bruit |
| Densités très différentes | possible | difficile : un seul `eps` |

> [!TIP]
> Pour choisir `eps` : tracer, triée, la distance de chaque point à son `min_samples`-ième voisin, et prendre la valeur
> au coude. **HDBSCAN** explore toutes les densités et dispense de `eps`.

> [!WARNING]
> Fondé sur des distances : [mettre à l'échelle](#ml-scaling-choice) les variables avant.
