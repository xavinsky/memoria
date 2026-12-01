---
title: Feature selection — corrélation & permutation importance
subgroup: Test
type: syntax
---

## Repérer les features redondantes (corrélation univariée)
Syntaxe:
```
corr = df.select_dtypes('number').**corr**()
corr_df = corr.stack().reset_index()
corr_df.columns = ['f1','f2','correlation']
```
Résultat: deux features très corrélées entre elles portent une information redondante — envisager d'en retirer une

## Piège : exclure la diagonale avant de trier
Syntaxe: corr_df = corr_df[corr_df['f1'] **!= corr_df['f2']**]
Résultat: chaque feature est corrélée à 1.0 avec elle-même — sans ce filtre, la diagonale (corrélation=1) noie le classement dès qu'on trie par force de corrélation

## Trier par force de corrélation
Syntaxe:
```
corr_df['abs_corr'] = corr_df['correlation'].**abs**()
corr_df.sort_values('abs_corr', ascending=False)
```
Résultat: sans abs(), une corrélation négative forte (-0.9) passerait après une positive faible (0.5) — trie par force du lien, pas par signe

## Feature Permutation Importance
Syntaxe:
```
from sklearn.inspection import permutation_importance
model.fit(X_train, y_train)
result = **permutation_importance**(model, X_val, y_val, n_repeats=10)
result.importances_mean
```
Résultat: mélange une feature et mesure la chute de score — grosse chute = feature importante. À calculer sur un jeu **tenu à l'écart** : sur le train, une feature de bruit apprise par cœur paraît importante

## Éliminer les features faibles et re-valider
Incorrect: choisir les features sur tout X, puis cross_validate sur ce même X
Syntaxe:
```
from sklearn.feature_selection import SelectFromModel
from sklearn.pipeline import make_pipeline
pipe = make_pipeline(**SelectFromModel**(RandomForestClassifier()), model)
cross_validate(pipe, X, y, cv=5)['test_score'].mean()
```
Résultat: la sélection est refaite dans chaque pli, sur ses seules données d'entraînement ; sinon le score est optimiste, même sur du bruit pur. RFECV choisit en plus le nombre de features par validation croisée
