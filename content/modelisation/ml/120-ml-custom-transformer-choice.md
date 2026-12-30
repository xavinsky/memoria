---
title: Transformers personnalisés — quand utiliser quoi
subgroup: Data Preparation
---

Au-delà des transformers Sklearn standards (SimpleImputer, StandardScaler, OneHotEncoder...), on a parfois besoin d'encapsuler sa propre logique dans un objet compatible Pipeline/ColumnTransformer.

:::compare
- **FunctionTransformer** : transformation **stateless** — qui n'apprend rien pendant `.fit()` (ex: log(X), un ratio entre deux colonnes). Encapsule une simple fonction Python, aucune classe à écrire.
- **Classe custom (TransformerMixin + BaseEstimator)** : transformation **stateful** — qui doit calculer **et** stocker une information pendant `.fit()` (ex: une moyenne apprise sur le train, réutilisée telle quelle sur le test). `FunctionTransformer` ne convient pas ici : rien n'est mémorisé entre `fit()` et `transform()`.
- **FeatureUnion** : pas une transformation en soi — applique plusieurs transformers en **parallèle** sur le même jeu de colonnes puis concatène les résultats. Utile pour **ajouter** une feature calculée en plus du preprocessing existant, sans remplacer les colonnes d'origine.
:::

**Exemple** : remplacer les valeurs extrêmes par une borne.

```
class Borne(TransformerMixin, BaseEstimator):
    def fit(self, X, y=None):
        self.haut_ = np.quantile(X, 0.99, axis=0)   # appris sur le train
        return self
    def transform(self, X):
        return np.minimum(X, self.haut_)            # réappliqué tel quel au test
```

Le `_` final signale une valeur apprise pendant `fit()`.

> [!TIP]
> `BaseEstimator` fournit `get_params()`/`set_params()` (requis par toute Pipeline) ; `TransformerMixin` fournit `fit_transform()` automatiquement à partir de `fit()` et `transform()` — cf. [Transformers personnalisés](#syn-ml-pipelines-custom), page Syntaxes, pour le squelette de classe.
