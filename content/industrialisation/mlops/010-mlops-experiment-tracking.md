---
title: Tracking d'expériences — MLflow, Weights & Biases
---

Un projet ML génère vite des dizaines d'expériences (hyperparamètres, dataset, code différents) — sans outil dédié, impossible de retrouver quelle run précise a produit quel modèle, avec quels paramètres.

:::compare
- **MLflow** : open-source, auto-hébergeable — logue paramètres/métriques/artifacts d'une run (`mlflow.log_param`/`log_metric`/`log_artifact`) et fournit un Model Registry pour versionner les modèles entraînés ; pour les LLM, il trace aussi les appels et les évalue
- **Weights & Biases (W&B)** : SaaS ou auto-hébergé (W&B Server) — dashboards collaboratifs riches, et des **sweeps** (recherche d'hyperparamètres) intégrés directement à l'outil
:::

> [!TIP]
> 👉 Ces outils s'appellent typiquement **autour** de la boucle d'entraînement (avant : log des hyperparamètres ; à chaque epoch : log des métriques ; à la fin : log du modèle comme artifact) — ils ne remplacent pas le code d'entraînement, ils l'instrumentent.

> [!TIP]
> 🔗 **Voir en pratique** : [ExemplIA ▸ LLMOps](https://tekio.org/exemplia/llmops.html) (MLflow : traces et évaluations) · [ExemplIA ▸ Tri des tickets](https://tekio.org/exemplia/tri-tickets.html) (runs comparés et alias du modèle servi)
