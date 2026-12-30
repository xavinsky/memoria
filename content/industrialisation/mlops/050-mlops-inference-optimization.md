---
title: Format d'inférence & moteurs — ONNX, TensorRT, vLLM
subgroup: Servir un modèle
notations: true
---

Pour l'exposer à une application, cf. [Servir un modèle](#mlops-model-serving). Un modèle brut sorti d'un script PyTorch de Data Scientist est souvent une horreur en termes de performance pure pour de la prod à grande échelle — trop lent, trop gourmand en mémoire.

:::compare
- **ONNX (Open Neural Network Exchange)** : format neutre de représentation d'un modèle ; un moteur comme **ONNX Runtime** l'exécute et l'optimise (CPU ou GPU), hors de l'écosystème Python
- **TensorRT** : optimiseur/moteur d'inférence bas niveau spécifique aux GPU NVIDIA — fusionne les couches ; la quantization se demande : en INT8 après entraînement, elle exige des données de **calibration** représentatives, et la précision du modèle est à revérifier
:::

### Le KV-cache

Pour générer le jeton suivant, l'[attention](#dl-transformer-attention) a besoin des keys et values de tous les
précédents. On les garde au lieu de les recalculer : plus rapide, mais cette mémoire grandit avec la longueur.

```math
\text{octets} = 2 \times n_{couches} \times n_{têtes} \times d_{tête} \times n_{jetons} \times \text{octets par nombre}
```

Le 2 compte les keys et les values. Pour 32 couches, 32 têtes de 128, 4 096 jetons sur 16 bits : 2 Gio **par
conversation**. Partager les keys et values entre têtes (8 jeux au lieu de 32) les ramène à 0,5 Gio.

### Regrouper les requêtes

![Batching statique et continu](../../diagrams/ops-batching.svg)

> [!WARNING]
> Servir un LLM avec une boucle PyTorch simple gaspille le GPU. Les **moteurs d'inférence LLM** combinent le [**continuous batching**](#mlops-observability-perf) et une gestion fine du KV-cache (**PagedAttention** dans vLLM). L'[article de vLLM](https://arxiv.org/abs/2309.06180) mesure un débit 2 à 4 fois supérieur à latence égale face à des moteurs déjà optimisés (FasterTransformer, Orca).

:::compare
- **Servir à plusieurs utilisateurs** : **vLLM**, **SGLang**
- **Faire tourner en local** : **llama.cpp** (format **GGUF**, CPU ou GPU), **Ollama**
:::

**TGI** (Text Generation Inference, Hugging Face) est en [mode maintenance](https://github.com/huggingface/text-generation-inference) : Hugging Face recommande vLLM, SGLang ou llama.cpp.

> [!TIP]
> Combinable avec la [Quantization/Distillation](#mlops-model-compression) : un modèle déjà quantizé exporté en ONNX/TensorRT cumule les deux gains.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Calcul à l'inférence](https://tekio.org/amelioria/calcul-inference.html) (méthode et exemple) · [ExemplIA ▸ Installation](https://tekio.org/exemplia/installation.html) (modèles servis en local et VRAM)
