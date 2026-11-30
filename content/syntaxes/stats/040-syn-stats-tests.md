---
title: Scipy.stats — tests d'hypothèse
type: syntax
---

## Comparer une moyenne à une valeur
Syntaxe:
```
from scipy import stats
r = stats.**ttest_1samp**(x, popmean=300)
r.statistic, r.pvalue
```
Résultat: t-test à un échantillon, bilatéral par défaut ; alternative="greater" ou "less" pour un test unilatéral — cf. [Test d'hypothèse](#inference-test-hypothese)

## Comparer les moyennes de deux groupes indépendants
Syntaxe: stats.**ttest_ind**(a, b, equal_var=False)
Résultat: test de Welch avec equal_var=False, qui ne suppose pas des variances égales — cf. [t-test](#inference-t-test)

## Comparer deux mesures sur les mêmes individus
Syntaxe: stats.**ttest_rel**(apres, avant)
Résultat: t-test apparié (avant / après, deux modèles sur les mêmes exemples) : porte sur les différences

## Deux groupes sans supposer la normalité
Syntaxe:
```
stats.**mannwhitneyu**(a, b)        # indépendants
stats.**wilcoxon**(apres, avant)    # appariés
```
Résultat: tests sur les rangs, peu sensibles aux valeurs extrêmes

## Plus de deux groupes
Syntaxe: stats.**f_oneway**(a, b, c)
Résultat: ANOVA à un facteur : « au moins une moyenne diffère », sans dire laquelle

## Comparer des proportions (A/B test sur un taux)
Syntaxe:
```
table = [[120, 880],   # A : convertis, non convertis
         [150, 850]]   # B
r = stats.**chi2_contingency**(table)
r.pvalue, r.expected_freq
```
Résultat: χ² d'indépendance (correction de continuité de Yates sur un tableau 2×2) ; avec de petits effectifs, stats.fisher_exact(table)

## Tester une proportion et son intervalle de confiance
Syntaxe:
```
r = stats.**binomtest**(61, 100, p=0.5)
r.pvalue
r.proportion_ci(method="wilson")
```
Résultat: ex: 61 succès sur 100 → p ≈ 0,035 et intervalle [0,51 ; 0,70]

## Vérifier la normalité
Syntaxe: stats.**shapiro**(x)
Résultat: H0 = les données sont gaussiennes ; une p-value élevée ne le prouve pas, et sur un gros échantillon un écart minime suffit à rejeter

## Corrélation et sa p-value
Syntaxe:
```
stats.**pearsonr**(x, y)    # linéaire
stats.**spearmanr**(x, y)   # monotone (rangs)
```
Résultat: coefficient (.statistic) et p-value (.pvalue)

## Intervalle de confiance d'une statistique quelconque
Syntaxe: stats.**bootstrap**((x,), np.median).confidence_interval
Résultat: rééchantillonnage avec remise : utile quand aucune formule n'existe (médiane, rapport, score d'un modèle) ; x est passé dans un tuple

## Corriger des comparaisons multiples
Syntaxe: stats.**false_discovery_control**(pvalues)
Résultat: p-values ajustées (Benjamini-Hochberg) ; ex: [0.01, 0.04, 0.2] → [0.03, 0.06, 0.2]
