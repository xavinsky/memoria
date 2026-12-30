---
title: Détection d'anomalies
subgroup: Modèles
subsubgroup: Clustering & anomalies
notations: true
---

[[NP:IsolationForest]] · [[NP:LocalOutlierFactor]] · [[NP:OneClassSVM]]

Repérer les observations qui ne ressemblent pas aux autres (fraude, panne, intrusion), souvent **sans étiquettes**.

![Isoler un point par des coupures aléatoires](../../diagrams/ml-isolation-forest.svg)

:::compare
- **Isolation Forest** : une anomalie s'isole en peu de coupures ; bon choix par défaut
- **Local Outlier Factor** : compare la densité autour d'un point à celle autour de ses voisins ; `novelty=True` pour juger de nouvelles données
- **One-Class SVM** : apprend une frontière autour des données normales ; sensible à l'échelle et aux réglages
:::

### Isolation Forest

1. Tirer un échantillon de $n$ points.
2. Construire un arbre : à chaque nœud, une variable et un seuil **au hasard**, jusqu'à isoler les points.
3. Recommencer pour des centaines d'arbres.
4. Pour un point, mesurer la profondeur moyenne $E[h]$ où il se retrouve seul.

Le score compare cette profondeur à la profondeur typique $c(n)$ :

```math
s = 2^{-E[h] / c(n)}
\qquad\qquad
c(n) \approx 2\big(\ln(n-1) + 0{,}577\big) - \frac{2(n-1)}{n}
```

| Profondeur moyenne | Score | Lecture |
|---|---|---|
| très petite | proche de 1 | anomalie |
| égale à $c(n)$ | 0,5 | ordinaire |
| bien plus grande | proche de 0 | au cœur des données |

Pour $n = 256$, $c(n) \approx 10{,}2$ : un point isolé en 4 coupures obtient $2^{-4/10{,}2} \approx 0{,}76$.

Dans scikit-learn, `predict` renvoie `1` (normal) ou `-1` (anomalie).

> [!TIP]
> Avec assez d'étiquettes, c'est une [classification déséquilibrée](#ml-balancing-concept), en général plus performante.

> [!WARNING]
> Évaluer en [précision et rappel](#ml-metrics-classification) sur des cas vérifiés, jamais en accuracy. Le seuil se
> choisit selon le nombre d'alertes qu'on peut traiter.
