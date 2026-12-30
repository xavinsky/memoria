---
title: Stationnarité & test ADF
subgroup: Modèles
subsubgroup: Séries temporelles
notations: true
---

**Stationnarité** — une Time Series est stationnaire quand le temps n'influence **pas** ses propriétés statistiques (moyenne, variance, autocorrélation). La plupart des méthodes de prévision (AR, MA, ARMA...) sont conçues pour des séries stationnaires : elles capturent des propriétés statistiques et les extrapolent dans le futur, ce qui suppose que ces propriétés restent valables.

![Avant et après différenciation](../../diagrams/ml-ts-stationarity.svg)

**Exemple** : la série $10, 13, 16, 19$ monte sans cesse ; ses différences $3, 3, 3$ sont constantes.

### Ce que teste ADF

Il ajuste la régression des variations sur le niveau précédent (et sur quelques variations passées) :

```math
\Delta Y_t = c + \gamma\, Y_{t-1} + \sum_{i=1}^{m} \delta_i\, \Delta Y_{t-i} + \epsilon_t
```

$\Delta Y_t = Y_t - Y_{t-1}$. Si $\gamma = 0$ (l'hypothèse $H_0$), rien ne rappelle la série vers un niveau : elle dérive
comme une marche au hasard. Si $\gamma < 0$, elle revient vers sa moyenne.

```math
H_0 : \text{la série n'est PAS stationnaire}
```

**Augmented Dickey-Fuller (ADF)** — test d'hypothèse sur la stationnarité (cf. [Test d'hypothèse](#inference-test-hypothese)) : p-value proche de 0 (p < 0.05) → on rejette H0 → série stationnaire.

:::compare
- **Décomposition** : retirer trend + seasonal, ne garder/prédire que les résidus (cf. [Décomposition](#ml-ts-decomposition))
- **Differencing** : $Y_{diff} = Y_t - Y_{t-1}$ — souvent suffisant en un seul ordre ; répéter (2nd ordre, etc.) jusqu'à stationnarité, sans sur-différencier
- **Transformation** : log ou Box-Cox — stabilise la variance, utile quand la série a un comportement exponentiel plutôt qu'un simple décalage de niveau
:::

> [!TIP]
> Ces trois méthodes se combinent : ex. déseasonnaliser (décomposition) **puis** linéariser (log) **puis** différencier une fois — cf. `ndiffs` (page Syntaxes) pour estimer automatiquement l'ordre de differencing nécessaire.
