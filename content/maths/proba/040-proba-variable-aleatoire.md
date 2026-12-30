---
title: Variable aléatoire (définition)
notations: true
---

```math
X : \Omega \to \mathbb{R}
```

**Variable aléatoire** — formalise le passage d'une issue qualitative (ex: "pile") à une valeur numérique manipulable (ex: 1) ; $\Omega$ = univers des issues possibles. Le support (range) de X = l'ensemble de ses valeurs possibles.

```math
pmf_X(x_i) = P(X = x_i)
```

**PMF** (Probability Mass Function — variable discrète, $x_i$ une valeur possible de X) — généralise la notation "P(X=k)" utilisée pour Bernoulli/Binomiale/Géométrique (cf. [Lois discrètes](#proba-lois-discretes)) ; équivalent discret de la pdf (densité) utilisée pour une variable continue (cf. [Loi normale](#inference-loi-normale)).

![La loi de X](../../diagrams/proba-random-variable.svg)

**Exemple** : on lance deux pièces, $X$ compte les piles. $\Omega$ = {FF, FP, PF, PP}, et $X$ prend les valeurs 0, 1, 2
avec les probabilités 0,25, 0,5 et 0,25. L'[espérance](#proba-lois-discretes) vaut
$0 \times 0{,}25 + 1 \times 0{,}5 + 2 \times 0{,}25 = 1$.

Les probabilités d'une loi sont positives et leur somme vaut 1.
