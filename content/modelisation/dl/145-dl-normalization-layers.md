---
title: Batch Normalization & Layer Normalization
subgroup: Régularisation
notations: true
---

[[P:BatchNormalization]] · [[P:LayerNormalization]]

Recentrer et réduire les activations **à l'intérieur** du réseau, puis leur appliquer une échelle $\gamma$ et un décalage $\beta$ appris : l'entraînement est plus stable et supporte un learning rate plus élevé.

```math
y = \gamma \, \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta
```

$\mu$ et $\sigma^2$ sont la moyenne et la variance des valeurs normalisées ensemble ; $\gamma$ et $\beta$ sont appris, ce qui
permet au réseau de retrouver l'échelle qui lui convient.

**Exemple** : les valeurs $(2, 4, 6, 8)$ ont pour moyenne 5 et pour variance 5. Normalisées :
$(-1{,}34 ; -0{,}45 ; 0{,}45 ; 1{,}34)$, de moyenne 0 et de variance 1.

```
      exemples →
   ┌──────────────┐     Batch Norm : une moyenne par ligne (un canal, tout le lot)
 c │ . . . . . .  │
 a │ . . . . . .  │     Layer Norm : une moyenne par colonne (un exemple, tous ses canaux)
 n │ . . . . . .  │
 a └──────────────┘
 ux
```

| | Batch Normalization | Layer Normalization |
|---|---|---|
| $\mu$, $\sigma$ calculés | par canal, sur le batch | par exemple, sur ses features |
| À l'inférence | moyennes mobiles apprises | même calcul qu'à l'entraînement |
| Petit batch | statistiques bruitées | sans effet |
| Usage habituel | CNN | Transformers, RNN |

> [!WARNING]
> BatchNorm se comporte différemment à l'entraînement et à l'inférence : `model.eval()` en PyTorch ; en [transfer learning](#dl-cnn-transfer-learning), la laisser en mode inférence pendant le fine-tuning.
