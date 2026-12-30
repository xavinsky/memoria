---
title: "Marge d'erreur d'un taux de réussite"
notations: true
---

On mesure un taux $\hat p$ sur $n$ cas indépendants, chacun réussi avec la probabilité $p$. Usage :
[Évaluer un Agent](#aieng-llm-evaluation-agents).

::::derivation {start=1}

:::step Un cas

$X_i$ vaut 1 si le cas réussit, 0 sinon : $E[X_i] = p$ et, comme $X_i^2 = X_i$, $Var(X_i) = p - p^2 = p(1-p)$.
:::

:::step La moyenne de n cas

```math
\hat p = \frac1n \sum_i X_i
\qquad
E[\hat p] = p
\qquad
Var(\hat p) = \frac{p(1-p)}{n}
```
:::

:::step Approcher par une loi normale

Pour $n$ assez grand, $\hat p$ suit à peu près une loi normale : 95 % de ses valeurs sont à moins de 1,96 écart-type de
$p$.

```math
\hat p \pm 1{,}96 \sqrt{\frac{\hat p(1-\hat p)}{n}}
```
:::

::::

![Marge selon le nombre de cas](../../diagrams/math-proportion.svg)

La marge diminue comme $1/\sqrt{n}$ : la diviser par 2 demande 4 fois plus de cas. L'approximation est mauvaise pour $n$
petit ou $\hat p$ proche de 0 ou 1 ; l'intervalle de Wilson est alors préférable.
