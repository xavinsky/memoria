---
title: Hyperparamètres — learning rate, batch size, epochs
subgroup: Optimisation
notations: true
---

Le **learning rate** contrôle l'amplitude du changement de θ à chaque update (cf. [Gradient Descent](#ml-gradient-descent)) — plus petit ⇒ plus d'epochs nécessaires pour converger. Un **scheduler** (ex: `ExponentialDecay`, cf. page Syntaxes) fait décroître automatiquement le learning rate pendant l'entraînement — grands pas au début (convergence rapide), petits pas vers la fin (évite d'osciller autour du minimum).

![Évolutions du taux d’apprentissage](../../diagrams/dl-lr-schedule.svg)

**Exemple** : 10 000 lignes en lots de 32 donnent $\lceil 312{,}5 \rceil = 313$ mises à jour par epoch, soit 6 260 en 20
epochs.

:::compare
- **batch_size petit** : gradient plus bruité, ce qui agit comme une régularisation et généralise souvent mieux, mais exploite mal le GPU
- **batch_size grand** : meilleur débit sur GPU, mais tend vers des minima "pointus" qui généralisent moins bien — à compenser par un learning rate plus élevé avec montée progressive (warmup)
:::

En pratique : 16 ou 32 pour des données réelles (images...), davantage pour de petits datasets tabulaires. Une puissance de 2 pour des raisons purement computationnelles (alignement mémoire).

```math
n_{updates/epoch} = \left\lceil \dfrac{n_{lignes\ train}}{batch\_size} \right\rceil
```

Le nombre d'**epochs** n'a pas besoin d'être fixé à l'avance : on en met "autant que possible", et on laisse l'**Early Stopping** (cf. [Early Stopping](#dl-early-stopping)) arrêter l'entraînement au bon moment plutôt que de deviner un nombre fixe.
