---
title: Schéma d'infrastructure — Inférence
subgroup: Architectures de référence
---

Exemple d'architecture **locale** pour servir un modèle en inférence — la réponse repasse par les mêmes Guardrails (filtrage de sortie) avant de revenir au Client (flux retour non représenté sur le schéma).

![](../../diagrams/infra-arch-inference-1.svg)

> [!TIP]
> 👉 Le modèle chargé par le Moteur d'inférence est en général déjà compressé (cf. [Quantization / Distillation](#mlops-model-compression), page MLOps) — réduit la VRAM nécessaire (cf. [Configuration Hardware](#infra-hardware-gpu)) et améliore le débit.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ Garde](https://tekio.org/exemplia/garde.html) (une réalisation exécutable, avec une partie de ces outils)
