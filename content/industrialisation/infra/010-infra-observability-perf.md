---
title: Observabilité de performance — latence, débit
subgroup: Supervision & Maintenance en Production
---

Une fois un modèle déployé (cf. [MLOps ▸ Format d'inférence & moteurs](#mlops-inference-optimization)), le monitoring d'infra classique (CPU/RAM/uptime) ne suffit pas — l'inférence, surtout pour un LLM, a ses propres métriques de performance à suivre en continu (**Observabilité**).

:::compare
- **Latence** : pour un LLM en streaming, se décompose en **TTFT** (Time To First Token — délai avant le premier token renvoyé) et **TPOT** (Time Per Output Token — délai entre chaque token suivant) ; TTFT domine la réactivité perçue, TPOT domine la vitesse de lecture perçue
- **Débit (throughput)** : volume traité par unité de temps — tokens/seconde ou requêtes/seconde ; se règle surtout au niveau du moteur d'inférence plutôt qu'au niveau applicatif (cf. [vLLM/SGLang](#mlops-inference-optimization), page MLOps)
:::

> [!TIP]
> 👉 Débit et latence s'opposent par la **taille du batch** : plus de requêtes traitées ensemble, plus de débit, mais chaque token d'une requête peut attendre davantage. Le **continuous batching** ajoute et retire des requêtes à chaque itération de décodage au lieu d'attendre la fin de tout un lot (batching statique) : le GPU reste occupé et l'attente diminue.
