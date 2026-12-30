---
title: Observabilité de performance — latence, débit
subgroup: Servir un modèle
notations: true
---

Une fois un modèle déployé (cf. [Format d'inférence & moteurs](#mlops-inference-optimization)), le monitoring d'infra classique (CPU/RAM/uptime) ne suffit pas — l'inférence, surtout pour un LLM, a ses propres métriques de performance à suivre en continu (**Observabilité**).

![Décomposer la latence](../../diagrams/ops-latency.svg)

**Exemple** : TTFT 0,4 s, TPOT 30 ms, 300 jetons : $0{,}4 + 299 \times 0{,}03 = 9{,}4$ s, dont 9 s d'écriture. Raccourcir
les réponses agit plus que tout.

### Combien de requêtes en parallèle

La **loi de Little** relie le nombre moyen de requêtes en cours $L$, le débit d'arrivée $\lambda$ et le temps moyen passé
$W$ :

```math
L = \lambda \, W
```

5 requêtes par seconde durant 9,4 s font 47 requêtes en cours : c'est ce que le moteur et la mémoire doivent tenir.
Suivre les **percentiles** (p95, p99) plutôt que la moyenne, qui masque les attentes longues.

:::compare
- **Latence** : pour un LLM en streaming, se décompose en **TTFT** (Time To First Token — délai avant le premier token renvoyé) et **TPOT** (Time Per Output Token — délai entre chaque token suivant) ; TTFT domine la réactivité perçue, TPOT domine la vitesse de lecture perçue
- **Débit (throughput)** : volume traité par unité de temps — tokens/seconde ou requêtes/seconde ; se règle surtout au niveau du moteur d'inférence plutôt qu'au niveau applicatif (cf. [vLLM/SGLang](#mlops-inference-optimization))
:::

> [!TIP]
> Débit et latence s'opposent par la **taille du batch** : plus de requêtes traitées ensemble, plus de débit, mais chaque token d'une requête peut attendre davantage. Le **continuous batching** ajoute et retire des requêtes à chaque itération de décodage au lieu d'attendre la fin de tout un lot (batching statique) : le GPU reste occupé et l'attente diminue.
