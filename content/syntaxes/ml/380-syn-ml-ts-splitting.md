---
title: Train/test split contigu & features autorégressives
subgroup: Time Series
type: syntax
columns:
  Objectif: col-objectif
  Syntaxe: col-syntaxe
  Params: col-params
  Explication: col-explication
---

## Split contigu (pas de shuffle)
Syntaxe:
```
train_size = 0.6
index = round(train_size * df.shape[0])
df_train = df.**iloc**[:index]
df_test = df.**iloc**[index:]
```
Params: -
Explication: **jamais** train_test_split classique — data leakage temporel (cf. page Modélisation ▸ Modèles ▸ Séries temporelles ▸ [Décomposition](#ml-ts-decomposition))

## Créer des features autorégressives (lags)
Syntaxe:
```
for i in range(1, 13):
    df[f't-{i}'] = df['value'].**shift**(i)
df.**dropna**(inplace=True)
```
Params: -
Explication: 1 colonne par lag ; dropna() retire les premières lignes incomplètes

## Moyenne mobile (lisser, isoler la tendance)
Syntaxe: df['roll_12'] = df['value'].**shift**(1).**rolling**(12).mean()
Params: fenêtre = nb de points glissants
Explication: moyenne des N points précédents — le shift(1) exclut la valeur du jour : sans lui, une feature qui sert à prédire value contient value (fuite). Pour seulement visualiser la tendance, shift(1) est inutile

## Moyenne mobile exponentielle
Syntaxe: df['ewm_3'] = df['value'].**shift**(1).**ewm**(halflife=3).mean()
Params: halflife : le poids d'un point est divisé par 2 tous les halflife pas
Explication: pondère les points récents plus fort que rolling() (poids décroissant exponentiellement) — même règle : une feature ne voit que le passé

## Baseline TS (prédire la valeur précédente)
Incorrect: y_pred = df_test['value'].**shift**(1)
Syntaxe: y_pred = df['value'].**shift**(1).**iloc**[index:]
Params: -
Explication: modèle le plus simple possible — point de comparaison minimal (cf. [Baseline Score](#syn-ml-baseline)). Décaler la série entière : la 1ère prédiction du test est la dernière valeur du train, et non NaN

## Encoder une variable cyclique (angle, heure, jour...)
Syntaxe:
```
radians = df['angle_deg'] * np.pi / 180
df['x'] = np.**cos**(radians)
df['y'] = np.**sin**(radians)
```
Params: -
Explication: une valeur brute (359° proche de 0°, 23h proche de 0h) trompe un modèle qui ne voit qu'un nombre — sin/cos replace la valeur sur un cercle, où le début et la fin de la période sont bien voisins
