---
title: Batch Normalization & Layer Normalization
subgroup: Régularisation
---

[[P:BatchNormalization]] · [[P:LayerNormalization]]

Recentrer et réduire les activations **à l'intérieur** du réseau, puis leur appliquer une échelle $\gamma$ et un décalage $\beta$ appris : l'entraînement est plus stable et supporte un learning rate plus élevé.

```math
y = \gamma \, \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} + \beta
```

| | Batch Normalization | Layer Normalization |
|---|---|---|
| $\mu$, $\sigma$ calculés | par canal, sur le batch | par exemple, sur ses features |
| À l'inférence | moyennes mobiles apprises | même calcul qu'à l'entraînement |
| Petit batch | statistiques bruitées | sans effet |
| Usage habituel | CNN | Transformers, RNN |

> [!WARNING]
> BatchNorm se comporte différemment à l'entraînement et à l'inférence : `model.eval()` en PyTorch ; en [transfer learning](#dl-cnn-transfer-learning), la laisser en mode inférence pendant le fine-tuning.
