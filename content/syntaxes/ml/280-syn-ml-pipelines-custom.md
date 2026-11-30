---
title: Transformers personnalisés
subgroup: Pipelines
type: syntax
columns:
  Nom: col-nom
  Syntaxe: col-formule
  Params: col-params
  Explication: col-explication
---

## FunctionTransformer — encapsuler une fonction
Incorrect: FunctionTransformer(**lambda** x: np.round(x, decimals=2))
Syntaxe:
```
from sklearn.preprocessing import FunctionTransformer
def arrondir(x):
    return np.round(x, decimals=2)
rounder = **FunctionTransformer**(arrondir)
```
Params: -
Explication: encapsule une fonction Python en Transformer Sklearn, pour des transformations stateless (qui n'apprennent rien pendant .fit()). Fonction nommée au niveau du module : une lambda ne se sérialise pas, le pipeline ne pourrait pas être sauvegardé

## Classe custom — transformation stateful
Syntaxe:
```
from sklearn.base import TransformerMixin, BaseEstimator
class MyTransformer(TransformerMixin, BaseEstimator):
    def **fit**(self, X, y=None):
        ...  # stocker ce qui doit être appris
        return self
    def **transform**(self, X, y=None):
        ...
        return X
```
Params: BaseEstimator fournit get_params()/set_params() ; TransformerMixin fournit fit_transform() à partir de fit()+transform()
Explication: nécessaire si la transformation est stateful (stocke une info pendant fit(), réutilisée dans transform(), ex: un scaler maison) — FunctionTransformer ne le permet pas
