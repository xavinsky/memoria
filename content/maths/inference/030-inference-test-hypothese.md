---
title: Test d'hypothèse (p-value)
notations: true
---

```math
H_0 \text{ (hypothèse par défaut, "rien ne change")} \qquad H_a \text{ (ce qu'on cherche à démontrer)}
```

Ex: $H_0$: μ=300s (le mode sombre ne change rien) — $H_a$: μ>300s (le mode sombre augmente le temps passé). **A/B test** = nom donné en pratique (produit/data) à un test d'hypothèse appliqué à une expérience : control group (groupe témoin) vs. treatment group (groupe traitement) — (1) assigner aléatoirement les utilisateurs aux deux groupes, (2) comparer les résultats avec un test d'hypothèse classique.

```math
\text{p-value} = P(\bar X \ge \text{valeur observée} \mid H_0 \text{ vraie})
```

> [!WARNING]
> La **p-value** (`1 - norm(mu0, sigma/np.sqrt(n)).cdf(valeur_observee)`) est la probabilité d'observer un résultat au moins aussi extrême que celui mesuré, **en supposant** que $H_0$ est vraie — ce n'est **pas** la probabilité que $H_0$ soit vraie (piège d'interprétation classique).

> [!TIP]
> Cette formule est **unilatérale** ($H_a$: μ>μ₀). Le cas le plus courant est **bilatéral** ($H_a$: μ≠μ₀), où les écarts dans les deux sens comptent : `2 * norm.sf(abs(z))`, avec z le score-z de la moyenne observée. Choisir avant l'expérience.

```math
\text{p-value} < \alpha \Rightarrow \text{on rejette } H_0 \text{ au profit de } H_a
```

**Règle de décision** ($\alpha$ = seuil de significativité, choisi **avant** l'expérience, souvent 0.05) — "on ne rejette pas $H_0$" ne veut pas dire "on accepte $H_0$", on manque juste de preuve pour la rejeter. Ne jamais changer $\alpha$ après coup pour faire pencher la décision dans le sens voulu.

:::compare
- **Type I (faux positif)** : rejeter $H_0$ alors qu'elle est vraie, proba = $\alpha$
- **Type II (faux négatif)** : ne pas rejeter $H_0$ alors qu'elle est fausse, proba = $\beta$
:::

![La zone de rejet](../../diagrams/inference-test.svg)

### Un test du début à la fin

1. $H_0$ : $\mu = 300$ s ; $H_a$ : $\mu > 300$ s ; seuil $\alpha = 0{,}05$, choisi d'avance.
2. On mesure $\bar x = 312$ s sur $n = 100$ personnes, avec $\sigma = 60$ s.
3. Écart standardisé : $z = (312 - 300) / (60/\sqrt{100}) = 2$.
4. p-value : $P(Z \geq 2) = 0{,}023$.
5. Elle est sous 0,05 : on rejette $H_0$. Cela ne dit pas que l'écart de 12 s est important.

```math
\text{Puissance} = 1 - \beta
```

**Puissance** = proba de détecter un effet réel quand il existe vraiment (ex: ne pas passer à côté d'une feature qui marche, ou d'un médicament efficace) — plus elle est grande, mieux c'est.

```math
n_{par\ groupe} \approx \dfrac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2\,\sigma^2}{\delta^2}
```

**Taille d'échantillon d'un A/B test** (comparaison de deux moyennes, bilatéral), à calculer **avant** : δ = plus petit écart qu'on veut détecter. Ex: α=0.05, puissance 80 %, δ=0.5σ → environ 63 par groupe.

> [!WARNING]
> **Comparaisons multiples** : avec 20 tests à 5 % où rien ne change, on attend un faux positif. Corriger le seuil (**Bonferroni** : α / nombre de tests) ou contrôler le taux de fausses découvertes (**FDR**, Benjamini-Hochberg). Syntaxes : [tests avec SciPy](#syn-stats-tests).
