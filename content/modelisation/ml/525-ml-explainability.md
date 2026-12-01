---
title: Explicabilité — importance, PDP, SHAP, LIME
subgroup: Model Tuning
---

**Expliquer** un modèle : dire quelles variables pèsent sur ses prédictions, en général (**global**) ou pour une observation donnée (**local**).

| Méthode | Portée | Principe |
|---|---|---|
| Coefficients, arbre peu profond | globale et locale | le modèle se lit directement |
| **Permutation importance** | globale | chute de la métrique quand on mélange une variable (`sklearn.inspection.permutation_importance`) |
| **PDP** / **ICE** | globale / locale | prédiction en fonction d'une variable, en moyenne (PDP) ou par observation (ICE) |
| **SHAP** | locale, agrégeable | répartit l'écart à la prédiction moyenne entre les variables (valeurs de Shapley) |
| **LIME** | locale | petit modèle linéaire ajusté autour de l'observation |

SHAP est additif : la prédiction est la valeur de base plus la somme des contributions $\phi_i$.

```math
f(x) = E[f(X)] + \sum_i \phi_i(x)
```

> [!WARNING]
> Mesurer l'importance sur un jeu **de validation**, pas d'entraînement. Des variables **corrélées** se partagent (ou se masquent) l'importance.

> [!WARNING]
> Une explication décrit **le modèle**, pas le monde : une forte contribution n'est pas une cause.
