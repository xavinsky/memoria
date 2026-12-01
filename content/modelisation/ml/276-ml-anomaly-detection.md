---
title: Détection d'anomalies
subgroup: Modèles
subsubgroup: Clustering & anomalies
---

[[NP:IsolationForest]] · [[NP:LocalOutlierFactor]] · [[NP:OneClassSVM]]

Repérer les observations qui ne ressemblent pas aux autres (fraude, panne, intrusion), souvent **sans étiquettes**.

:::compare
- **Isolation Forest** : des coupures aléatoires isolent une anomalie en peu d'étapes ; bon choix par défaut
- **Local Outlier Factor** : compare la densité autour d'un point à celle autour de ses voisins ; `novelty=True` pour juger de nouvelles données
- **One-Class SVM** : apprend une frontière autour des données normales ; sensible à l'échelle et aux réglages
:::

Dans scikit-learn, `predict` renvoie `1` (normal) ou `-1` (anomalie).

> [!TIP]
> Avec des étiquettes en nombre suffisant, c'est une [classification déséquilibrée](#ml-balancing-concept), en général plus performante.

> [!WARNING]
> Évaluer en [précision et rappel](#ml-metrics-classification) sur quelques cas vérifiés, jamais en accuracy. Le seuil se choisit selon le nombre d'alertes qu'on peut traiter.
