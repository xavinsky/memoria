---
title: Schéma d'infrastructure — Inférence
subgroup: Architectures de référence
---

Exemple d'architecture **locale** pour servir un modèle en inférence — la réponse repasse par les mêmes Guardrails (filtrage de sortie) avant de revenir au Client (flux retour non représenté sur le schéma).

![](../../diagrams/infra-arch-inference-1.svg)

### Le parcours d'une requête

1. Le client appelle une **API**, qui vérifie l'identité et les quotas.
2. Les **guardrails** d'entrée filtrent la demande.
3. Le **moteur d'inférence** la regroupe avec d'autres et génère la réponse, jeton par jeton.
4. La réponse repasse par les filtres de sortie et repart en flux.
5. Chaque étape laisse une **trace** (durées, jetons), et des métriques alimentent les alertes.

> [!TIP]
> Le modèle chargé par le Moteur d'inférence est en général déjà compressé (cf. [Quantization / Distillation](#mlops-model-compression), page MLOps) — réduit la VRAM nécessaire (cf. [Configuration Hardware](#infra-hardware-gpu)) et améliore le débit.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Garde](https://tekio.org/exemplia/garde.html) (une réalisation exécutable, avec une partie de ces outils)
