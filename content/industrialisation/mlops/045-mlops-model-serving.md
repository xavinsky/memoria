---
title: Servir un modèle — API, moteur, formats
subgroup: Déploiement & Optimisation Hardware
---

**Servir** un modèle : l'exposer à une application, le plus souvent par une API HTTP, avec une latence et un débit tenables (cf. [Latence & débit](#infra-observability-perf)).

:::compare
- **Modèle ML classique** : une API écrite avec [FastAPI](https://fastapi.tiangolo.com/), le modèle chargé une fois au démarrage
- **Plateforme de serving** : [BentoML](https://github.com/bentoml/BentoML), [KServe](https://kserve.github.io/website/) (Kubernetes), [Triton](https://docs.nvidia.com/triton-inference-server/) — batching, versions, montée en charge
- **LLM** : un [moteur d'inférence](#mlops-inference-optimization) (vLLM, SGLang, Ollama) qui expose une [API compatible OpenAI](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html) : l'application change d'adresse, pas de code
:::

:::compare
- **safetensors** : format de poids qui ne contient que des tenseurs ([documentation](https://huggingface.co/docs/safetensors/index))
- **GGUF** : poids et métadonnées en un fichier, souvent quantifiés, pour llama.cpp et Ollama
- **pickle (.pkl, .joblib, anciens .pt)** : charger le fichier peut **exécuter du code** ; ne jamais charger un fichier d'origine inconnue
:::

> [!TIP]
> 👉 **Sortie structurée** : quand l'application lit la réponse d'un LLM, imposer un **JSON Schema** ; le moteur contraint le décodage pour que chaque token reste conforme (*décodage contraint*). La forme est garantie, pas le contenu : valider les valeurs dans le code.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ Installation](https://tekio.org/exemplia/installation.html) (modèles servis en local) · [MemorIA GCP ▸ Entraîner et servir](https://tekio.org/memoria-gcp/entrainer-et-servir.html) (endpoints gérés)
