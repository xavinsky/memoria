---
title: "Seuil de décision : le choisir par les coûts"
notations: true
---

$p$ est la probabilité qu'un cas soit positif, $c_{FP}$ le coût d'une fausse alerte, $c_{FN}$ celui d'un positif raté.
Une décision juste ne coûte rien. Modèle : [Choisir sa métrique](#ml-choose-metric).

::::derivation {start=1}

:::step Coût attendu de chaque décision

```math
\text{Alerter} : (1-p)\, c_{FP}
\qquad
\text{Ne pas alerter} : p\, c_{FN}
```
:::

:::step Alerter quand c'est moins cher

```math
(1-p)\, c_{FP} < p\, c_{FN}
```
:::

:::step Isoler p

```math
p > \frac{c_{FP}}{c_{FP} + c_{FN}}
```
:::

::::

![Les deux coûts](../../diagrams/math-seuil.svg)

Le schéma prend $c_{FP} = 5$ et $c_{FN} = 100$.

Des coûts égaux redonnent 0,5. La règle demande de vraies probabilités : un modèle mal
[calibré](#ml-calibration) se recalibre d'abord, ou le seuil se choisit sur un jeu de validation.
