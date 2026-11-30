---
title: Format d'inférence & moteurs — ONNX, TensorRT, vLLM
subgroup: Déploiement & Optimisation Hardware
---

Un modèle brut sorti d'un script PyTorch de Data Scientist est souvent une horreur en termes de performance pure pour de la prod à grande échelle — trop lent, trop gourmand en mémoire.

:::compare
- **ONNX (Open Neural Network Exchange)** : format neutre de représentation d'un modèle ; un moteur comme **ONNX Runtime** l'exécute et l'optimise (CPU ou GPU), hors de l'écosystème Python
- **TensorRT** : optimiseur/moteur d'inférence bas niveau spécifique aux GPU NVIDIA — fusionne les couches ; la quantization se demande : en INT8 après entraînement, elle exige des données de **calibration** représentatives, et la précision du modèle est à revérifier
:::

> [!WARNING]
> ⚠️ Faire tourner un LLM en prod avec du code PyTorch classique est intenable en mémoire. Les **moteurs d'inférence LLM** (**vLLM**, **TGI** — Text Generation Inference) gèrent l'optimisation de la mémoire VRAM (via le **PagedAttention**) pour multiplier le débit par 2 à 4.

> [!TIP]
> 👉 Combinable avec la [Quantization/Distillation](#mlops-model-compression) : un modèle déjà quantizé exporté en ONNX/TensorRT cumule les deux gains.

> [!TIP]
> 🔗 **Voir en pratique** : [AmeliorIA ▸ Calcul à l'inférence](https://tekio.org/amelioria/calcul-inference.html) (méthode et exemple) · [ExemplIA ▸ Installation](https://tekio.org/exemplia/installation.html) (modèles servis en local et VRAM)
