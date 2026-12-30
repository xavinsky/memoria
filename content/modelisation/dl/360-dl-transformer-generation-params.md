---
title: Contrôler la génération — Temperature, Top-k, Top-p
subgroup: LLM
subsubgroup: Transformers
notations: true
---

Un modèle decoder-only choisit toujours son prochain token en fonction des probabilités du dernier softmax — ces paramètres contrôlent **comment** ce token est choisi parmi ces probabilités, pas le modèle lui-même.

### Comment un token est choisi

1. Le modèle donne un score $z_w$ à chaque token $w$ du vocabulaire.
2. La température $T$ divise les scores, puis le [softmax](#math-ml-softmax) donne les probabilités.
3. Top-k ou top-p écartent les tokens improbables, et on renormalise.
4. On tire un token selon ces probabilités, on l'ajoute au texte, et on recommence.

```math
p_w = \frac{e^{z_w / T}}{\sum_{u} e^{z_u / T}}
```

![Effet de la température](../../diagrams/dl-temperature.svg)

Avec $T \to 0$, le meilleur token est toujours choisi. Sur l'exemple à $T = 1$, un top-p de 0,9 garde « chat » (0,67)
et « chien » (cumul 0,91), et écarte « vélo ».

:::compare
- **Temperature** : contrôle le hasard du choix : basse = déterministe/répétitif, haute = créatif/aléatoire (typiquement entre 0 et 1 ou 2)
- **Top-k** : ne considère que les k tokens les plus probables, même s'ils cumulent une faible probabilité totale
- **Top-p (nucleus sampling)** : considère les tokens les plus probables jusqu'à cumuler une probabilité p, quel que soit leur nombre
- **Max tokens** : longueur maximale de la génération — arrête la génération, même en plein milieu d'une phrase
:::
