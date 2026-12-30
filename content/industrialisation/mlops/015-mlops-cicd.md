---
title: Orchestration & CI/CD d'un modèle
---

Un modèle en production se reconstruit : nouvelles données, nouveau code, nouvelle version. Le pipeline doit se rejouer sans manipulation à la main.

![Le pipeline](../../diagrams/ops-cicd.svg)

1. **Contrôler les données** : types, plages, valeurs manquantes ([Great Expectations](https://docs.greatexpectations.io/docs/), [Pandera](https://pandera.readthedocs.io/))
2. **Entraîner** et tracer le run (cf. [Tracking d'expériences](#mlops-experiment-tracking))
3. **Évaluer** sur un jeu figé et comparer au modèle en service : une non-régression bloque la suite
4. **Enregistrer** la version dans un Model Registry, puis la **promouvoir** (alias du modèle servi)
5. **Déployer** progressivement (une part du trafic), surveiller, pouvoir revenir en arrière

**Une règle de non-régression** se code, par exemple : refuser le candidat si son F1 sur le jeu figé est inférieur à
celui du modèle servi de plus de 0,01, ou si le score d'un sous-groupe suivi chute. Sans règle écrite, chaque livraison se
discute.

:::compare
- **Orchestrateur** : enchaîne ces étapes, les planifie et relance ce qui échoue — [Airflow](https://airflow.apache.org/docs/), [Prefect](https://docs.prefect.io/), [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/), ZenML
- **CI/CD** : à chaque changement de code, tests et lint ; puis construction et déploiement du service
:::

> [!WARNING]
> **Trois choses à versionner ensemble** : le code, les données et le modèle. Sans l'une des trois, un résultat ne se reproduit pas.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Tri des tickets](https://tekio.org/exemplia/tri-tickets.html) (runs comparés, alias champion) · [MemorIA GCP ▸ CI/CD data et IA](https://tekio.org/memoria-gcp/cicd-data-ia.html)
