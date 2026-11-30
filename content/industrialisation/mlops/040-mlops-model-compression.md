---
title: Compresser un modèle — Quantization & Distillation
subgroup: Déploiement & Optimisation Hardware
---

Un LLM entier pèse souvent des dizaines/centaines de Go — trop lourd et lent pour un déploiement offline, mobile, ou sur du matériel limité. Deux techniques réduisent sa taille sans repartir de zéro.

:::compare
- **Quantization** : stocke les poids sur moins de bits : 16-bit, 8-bit, et couramment **4-bit** pour un LLM (GPTQ, AWQ, NF4, GGUF Q4) — modèle plus petit, calculs souvent plus rapides ; la perte de précision dépend de la méthode et du nombre de bits, à mesurer. Appliquée après l'entraînement (PTQ) ou prise en compte pendant (QAT)
- **Distillation** : entraîne un petit modèle ("élève") à imiter la DISTRIBUTION DE PROBABILITÉ d'un grand modèle ("professeur"), en réduisant leur [divergence KL](#proba-entropie-kl) — pas seulement ses labels finaux — ex: DistilBERT, 40% plus petit que BERT pour 97% de ses performances
:::

> [!TIP]
> 👉 Les deux techniques sont combinables et cumulables avec le PEFT (cf. [Adapter un LLM](#aieng-llm-adapt)) — ex: QLoRA = LoRA appliqué à un modèle déjà quantizé.

> [!TIP]
> 🔗 **Voir en pratique** : [AmeliorIA ▸ Quantification](https://tekio.org/amelioria/quantification.html) (méthode et exemple) · [AmeliorIA ▸ Distillation](https://tekio.org/amelioria/distillation.html) (méthode et exemple) · [AmeliorIA ▸ Élagage](https://tekio.org/amelioria/elagage.html) (méthode et exemple)
