---
title: Validation croisée manuelle en Deep Learning
subgroup: Optimisation
---

`cross_val_score` (Sklearn, cf. [Cross-Validation](#ml-cross-validation-concept)) ne fonctionne pas directement sur un modèle Keras — quand un simple holdout ne suffit pas (score jugé trop instable selon le split), il faut coder la boucle K-Fold à la main.

1. Découper les indices avec `KFold` (Sklearn) plutôt que les données elles-mêmes — permet d'indexer X **et** y de façon cohérente à chaque fold
2. À **chaque** fold : refaire le preprocessing (`.fit_transform` sur le train du fold, `.transform` sur sa validation) — jamais le préprocesseur global, sous peine de fuite de données entre folds
3. Réinitialiser un modèle **neuf** à chaque fold (`initialize_model()`) — jamais réutiliser les poids d'un fold précédent
4. Entraîner avec `validation_data=` puis lire `history.history['val_loss']` pour récupérer le score de ce fold

![Cinq plis](../../diagrams/ml-cross-validation.svg)

```
for i_train, i_val in KFold(5, shuffle=True, random_state=0).split(X):
    prep = StandardScaler().**fit**(X[i_train])      # appris sur le train du pli
    model = **initialize_model**()                   # poids neufs
    model.fit(prep.transform(X[i_train]), y[i_train], epochs=200,
              validation_data=(prep.transform(X[i_val]), y[i_val]),
              callbacks=[EarlyStopping(patience=10, restore_best_weights=True)], verbose=0)
    scores.append(model.**evaluate**(prep.transform(X[i_val]), y[i_val], verbose=0))
```

> [!WARNING]
> Cette boucle entraîne K modèles complets — d'où le coût déjà signalé ci-dessus. En pratique, on la réserve aux cas où le budget de calcul le permet **et** où le holdout seul laisse un doute réel sur la stabilité du score (grande variance suspectée entre splits).
