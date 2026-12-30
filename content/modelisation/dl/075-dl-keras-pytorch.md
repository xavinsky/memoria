---
title: Keras ou PyTorch — la même chose, écrite autrement
subgroup: Fondamentaux
---

Les deux bibliothèques construisent les mêmes réseaux. La différence de fond : **Keras cache la boucle d'entraînement** dans `fit()`, **PyTorch l'écrit en clair**. Keras est utilisé dans les cartes de syntaxes de base ; PyTorch domine l'écosystème des LLM (Hugging Face, PEFT, TRL).

1. **optimizer.zero_grad()** : remettre les gradients à zéro (PyTorch les additionne sinon)
2. **forward** : `pred = model(xb)`
3. **loss** : `loss = loss_fn(pred, yb)`
4. **backward** : `loss.backward()` calcule les gradients (cf. [Rétropropagation](#dl-backpropagation))
5. **step** : `optimizer.step()` met à jour les poids

La même boucle en entier :

```
for epoch in range(10):
    model.**train**()
    for xb, yb in loader:              # un lot à la fois
        optimizer.**zero_grad**()
        loss = loss_fn(model(xb), yb)
        loss.**backward**()
        optimizer.**step**()
    model.**eval**()
    with torch.**inference_mode**():     # validation, sans gradient
        val = loss_fn(model(x_val), y_val)
```

| Notion | Keras | PyTorch |
|---|---|---|
| Empiler des couches | `Sequential` | `nn.Sequential`, ou une classe `nn.Module` |
| Couche dense | `layers.Dense(10)` | `nn.Linear(entrée, 10)` |
| Activation de sortie | dans la dernière couche | souvent incluse dans la loss (logits) |
| Loss et optimizer | `model.compile` | deux objets séparés |
| Entraînement | `model.fit` | boucle écrite, ou `Trainer` (Hugging Face) |
| Suivi, arrêt précoce | callbacks | code dans la boucle, ou PyTorch Lightning |
| Dropout, BatchNorm | actifs seulement dans `fit` | `model.train()` / `model.eval()` à la main |
| Inférence | `model.predict` | `model(x)` sous `torch.inference_mode()` |
| Sauvegarde | `model.save` (architecture et poids) | `torch.save(model.state_dict(), …)` (poids) |

> [!WARNING]
> **Oublier `model.eval()`** laisse le Dropout actif et fausse les prédictions, sans aucune erreur.

> [!TIP]
> Syntaxes côte à côte : [Sequential](#syn-dl-sequential), [Compiler & entraîner](#syn-dl-compile-fit), [Historique](#syn-dl-history), [Early Stopping](#syn-dl-early-stopping), [Sauvegarder un modèle](#syn-dl-save-load).

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ PEFT](https://tekio.org/amelioria/peft.html) (méthode et exemple en PyTorch)
