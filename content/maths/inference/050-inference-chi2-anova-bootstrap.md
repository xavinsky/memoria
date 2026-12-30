---
title: χ², ANOVA & bootstrap
notations: true
---

Au-delà de la comparaison de deux moyennes (cf. [t-test](#inference-t-test)), trois outils couvrent les catégories, les moyennes de plusieurs groupes et les statistiques sans formule. Même logique de décision que tout [test d'hypothèse](#inference-test-hypothese).

```math
\chi^2 = \sum_{cases} \dfrac{(O - E)^2}{E}
```

**Test du χ²** (variables **catégorielles**) : compare les effectifs observés $O$ aux effectifs attendus $E$ sous $H_0$. **Indépendance** entre deux variables d'un tableau croisé ($(l-1)(c-1)$ degrés de liberté) ou **adéquation** à une répartition théorique ($k-1$). Ex: 120 conversions sur 1 000 contre 150 sur 1 000 → p ≈ 0,058 : l'écart ne suffit pas à rejeter $H_0$ à 5 %.

> [!WARNING]
> Le χ² est une approximation : peu fiable quand des effectifs attendus sont inférieurs à 5 (test exact de Fisher). Il porte sur des **effectifs**, jamais sur des pourcentages.

**Le calcul de l'exemple** : 270 conversions sur 2 000 en tout, donc 135 attendues et 865 non-conversions attendues par
groupe. La somme $\sum (O-E)^2/E$ vaut 3,85 ; `scipy` applique par défaut la correction de Yates aux tableaux 2 × 2, qui
la ramène à 3,60 et donne p ≈ 0,058.

```math
F = \dfrac{SC_{inter}/(k-1)}{SC_{intra}/(N-k)}
```

**ANOVA à un facteur** : $H_0$ = les $k$ groupes ont la même moyenne. $F$ rapporte la dispersion **entre** les groupes à la dispersion **à l'intérieur** des groupes. Ex: [4,5,6], [6,7,8], [8,9,10] → F = 12, p = 0,008.

![Entre et à l’intérieur](../../diagrams/inference-anova.svg)

Ici $SC_{inter} = 3 \times (4 + 0 + 4) = 24$ et $SC_{intra} = 3 \times 2 = 6$, d'où
$F = \frac{24/2}{6/6} = 12$.

> [!TIP]
> L'ANOVA dit qu'**au moins une** moyenne diffère, pas laquelle : comparer ensuite deux à deux avec une correction (Tukey, Bonferroni). Elle suppose des résidus à peu près normaux et des variances voisines ; sinon, Kruskal-Wallis.

**Bootstrap** : estimer l'incertitude d'une statistique **sans formule** (médiane, rapport, score d'un modèle sur un jeu de test).

1. Tirer **avec remise** un échantillon de même taille que les données
2. Calculer la statistique sur ce tirage
3. Répéter des milliers de fois : la dispersion obtenue donne l'intervalle de confiance (ex: percentiles 2,5 et 97,5)

> [!WARNING]
> Le bootstrap ne crée pas d'information : un échantillon petit ou biaisé donne un intervalle trompeur. Des observations liées (séries temporelles, plusieurs lignes par client) se tirent par blocs ou par groupe.

> [!TIP]
> Syntaxes : [tests avec SciPy](#syn-stats-tests).
