---
title: Compresser un modèle — Quantization & Distillation
subgroup: Servir un modèle
notations: true
---

Un LLM entier pèse souvent des dizaines/centaines de Go — trop lourd et lent pour un déploiement offline, mobile, ou sur du matériel limité. Deux techniques réduisent sa taille sans repartir de zéro.

![Arrondir sur une grille](../../diagrams/ops-quantization.svg)

![Effet sur la mémoire](../../diagrams/ops-model-size.svg)

### La quantification en formules

Chaque valeur $x$ est remplacée par un entier $q$, avec une échelle $s$ et un zéro $z$ :

```math
q = \text{round}\Big(\frac{x}{s}\Big) + z
\qquad
\hat x = s\,(q - z)
```

**Exemple** sur 8 bits, pour des valeurs entre −1 et 1,55 : $s = 2{,}55 / 255 = 0{,}01$ et $z = 100$. La valeur 0,437
devient 144, relue 0,44. L'erreur d'arrondi vaut au plus $s/2$ : une valeur extrême élargit la grille et dégrade toutes
les autres, d'où une échelle par groupe de poids.

### La distillation en formule

L'élève apprend les probabilités du professeur, adoucies par une température $T$ :

```math
L = T^2 \; KL\big(\text{softmax}(z_{prof}/T) \,\|\, \text{softmax}(z_{eleve}/T)\big)
```

$z$ sont les scores avant softmax. Les probabilités adoucies disent quelles erreurs sont « presque justes ». Le facteur
$T^2$ garde des gradients de même ordre quand $T$ change.

:::compare
- **Quantization** : stocke les poids sur moins de bits : 16-bit, 8-bit, et couramment **4-bit** pour un LLM (GPTQ, AWQ, NF4, GGUF Q4) — modèle plus petit, calculs souvent plus rapides ; la perte de précision dépend de la méthode et du nombre de bits, à mesurer. Appliquée après l'entraînement (PTQ) ou prise en compte pendant (QAT)
- **Distillation** : entraîne un petit modèle ("élève") à imiter la **distribution de probabilité** d'un grand modèle ("professeur"), en réduisant leur [divergence KL](#proba-entropie-kl) — pas seulement ses labels finaux — ex: DistilBERT, 40% plus petit que BERT pour 97% de ses performances
:::

> [!TIP]
> Les deux techniques sont combinables et cumulables avec le PEFT (cf. [Adapter un LLM](#aieng-llm-adapt)) — ex: QLoRA = LoRA appliqué à un modèle déjà quantizé.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Quantification](https://tekio.org/amelioria/quantification.html) (méthode et exemple) · [AmeliorIA ▸ Distillation](https://tekio.org/amelioria/distillation.html) (méthode et exemple) · [AmeliorIA ▸ Élagage](https://tekio.org/amelioria/elagage.html) (méthode et exemple)
