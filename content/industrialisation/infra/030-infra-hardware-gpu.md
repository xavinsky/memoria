---
title: Configuration Hardware — GPU NVIDIA vs AMD
subgroup: Matériel
---

Entraîner ou faire tourner un modèle DL/LLM en local dépend fortement du GPU disponible — la **VRAM** (mémoire vidéo) est souvent le facteur limitant **avant** la puissance de calcul pure : charger un modèle + ses activations doit tenir en VRAM.

:::compare
- **NVIDIA (CUDA)** : écosystème dominant en Deep Learning — quasi tous les frameworks (PyTorch, TensorFlow) et outils d'optimisation (TensorRT, vLLM) sont d'abord conçus pour CUDA ; le choix par défaut le plus sûr
- **AMD (ROCm)** : alternative open-source à CUDA — support croissant mais encore partiel selon les frameworks, à vérifier au cas par cas avant de s'y engager
:::

> [!WARNING]
> Pour un LLM en local, la taille du modèle (nombre de paramètres × précision, cf. [Quantization](#mlops-model-compression), page MLOps) doit tenir en VRAM — ex: les **poids** d'un modèle 7B en 16-bit occupent environ 14 Go, réductibles via la quantization (8-bit ≈ 7 Go, 4-bit ≈ 3.5 Go).

![Ce qui occupe la mémoire](../../diagrams/infra-vram.svg)

**Règle de calcul** pour les poids : nombre de paramètres × octets par paramètre (32 bits = 4 octets, 16 bits = 2, 4 bits
= 0,5). Un GPU de 12 Go fait tourner un modèle 7B en 4 bits avec de la marge pour le contexte, pas en 16 bits.

:::compare
- **En inférence** : poids + **KV-cache**, qui croît avec la longueur du contexte et le nombre de requêtes simultanées (Llama 2 7B en 16-bit : environ 0,5 Mo par token, soit 2 Go pour une requête de 4 096 tokens)
- **En entraînement** : poids + gradients + états de l'optimiseur (AdamW en garde deux par paramètre) + activations, soit plusieurs fois la taille des poids
:::
