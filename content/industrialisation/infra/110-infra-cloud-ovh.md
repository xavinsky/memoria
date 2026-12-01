---
title: OVHcloud
subgroup: Cloud
---

Contrairement aux 3 hyperscalers ([GCP](#infra-cloud-gcp), [AWS](#infra-cloud-aws), [Azure](#infra-cloud-azure)), **OVHcloud** est un acteur européen (français), avec un catalogue IA/ML plus resserré — équivalences GCP indiquées quand elles existent, sinon signalé explicitement.

:::category Données & Analytics {#cat-ovh-data}
stocker, interroger et gouverner la donnée **en amont** d'un modèle.
:::

:::compare
- **Data Platform** : lakehouse construit sur Object Storage + Apache Iceberg + Trino (stack open-source) — équivalent **partiel** de BigQuery/Lakehouse, sur une base ouverte plutôt qu'un moteur propriétaire — [doc officielle](https://docs.ovhcloud.com/en/guides/public-cloud/data-platform/landing-page-data-platform)
- **Analytics Manager** : requêtage SQL + dashboards (compatible Power BI/Tableau) sur le Data Platform — équivalent **partiel** de BigQuery côté requêtage/visualisation — [doc officielle](https://www.ovhcloud.com/en/public-cloud/analytics-manager/)
- **Data Processing** : traitement Apache Spark managé — équivalent OVHcloud de Managed Service for Apache Spark/EMR — [doc officielle](https://www.ovhcloud.com/en/public-cloud/data-processing-engine/)
- **Managed Databases** : catalogue de bases managées (Kafka, PostgreSQL, MySQL, Cassandra, OpenSearch...) — briques individuelles, pas un service de gouvernance unifié comme Knowledge Catalog/Lake Formation — [doc officielle](https://www.ovhcloud.com/en/public-cloud/databases/)
:::

> [!TIP]
> 👉 Pas d'équivalent trouvé chez OVHcloud pour **BigQuery ML** (entraîner un modèle directement en SQL) ni pour **Managed Service for Apache Airflow/MWAA** (orchestration de pipelines managée) — à combiner soi-même (Airflow auto-hébergé, ou orchestration via le Managed Kubernetes ci-dessous).

---

:::category Plateforme MLOps & Compute {#cat-ovh-mlops}
entraîner, déployer et monitorer **vos** modèles.
:::

:::compare
- **AI Training** : entraîne un modèle sur un ou plusieurs nœuds CPU/GPU (PyTorch, TensorFlow, Scikit-learn) — équivalent **partiel** (côté training) de la plateforme MLOps de GCP/AWS — [doc officielle](https://www.ovhcloud.com/en/public-cloud/ai-training/)
- **AI Deploy** : déploie un modèle en production avec un point d'accès API — équivalent **partiel** (côté hosting/serving) de la plateforme MLOps de GCP/AWS — [doc officielle](https://www.ovhcloud.com/en/public-cloud/ai-deploy/)
- **AI Notebooks** : notebooks Jupyter/VS Code managés, démarrage instantané — équivalent OVHcloud d'Agent Platform Workbench/SageMaker Studio — [doc officielle](https://www.ovhcloud.com/en/public-cloud/ai-notebooks/)
:::

👉 Compute :

:::compare
- **Public Cloud — instances GPU** : instances GPU NVIDIA à la demande, généralement moins chères que chez les hyperscalers américains — équivalent OVHcloud de Compute Engine/EC2 + GPU — [doc officielle](https://www.ovhcloud.com/en/public-cloud/gpu/)
- **Managed Kubernetes Service (MKS)** : cluster Kubernetes managé — équivalent OVHcloud de GKE/EKS, utilisé par ex. pour déployer un moteur d'inférence (vLLM) à grande échelle — [doc officielle](https://www.ovhcloud.com/en/public-cloud/kubernetes/)
:::

> [!TIP]
> 👉 Pas d'accélérateur IA propriétaire chez OVHcloud (aucun équivalent au TPU/Trainium-Inferentia) — uniquement du GPU NVIDIA. Pas d'équivalent trouvé non plus pour un **Feature Store** managé (cf. Feast en open-source, [Feature Store](#mlops-feature-store), page MLOps, pour combler ce manque soi-même).

:::compare
- **Managed OpenSearch** : moteur vectoriel managé — équivalent OVHcloud de Vector Search/OpenSearch Service, pour un RAG (cf. [Vector Databases & recherche avancée](#aieng-rag-vectordb-strategies), page AI Engineering) — [doc officielle](https://docs.ovhcloud.com/en/guides/public-cloud/databases/opensearch-getting-started)
:::

---

:::category Modèles & Agents {#cat-ovh-models-agents}
partir d'un modèle/agent **déjà** construit plutôt que de zéro.
:::

:::compare
- **AI Endpoints** : catalogue de plus de 20 modèles à poids ouverts managés, servis en serverless (Llama, Mistral, Qwen, Whisper, Olala d'OVHcloud, voix de synthèse...), complété par des modèles de partenaires — équivalent OVHcloud de Model Garden/Bedrock — [doc officielle](https://www.ovhcloud.com/en/public-cloud/ai-endpoints/)
:::

> [!TIP]
> 👉 Construction d'agents et RAG managé sont annoncés en alpha (au 19 novembre 2026) : **[AI Agents](https://labs.ovhcloud.com/en/ai-agents/)** à partir de décembre 2026 et **[AI Search](https://labs.ovhcloud.com/en/ai-search/)** à partir de janvier 2027. Pour la production, construire soi-même sur AI Endpoints + AI Deploy avec un framework comme LangGraph (cf. [Agents LLM](#aieng-agents), page AI Engineering).

---

:::category APIs IA pré-entraînées {#cat-ovh-apis}
appeler un modèle **déjà** entraîné pour une tâche standard (perception).
:::

Contrairement à GCP/AWS, OVHcloud ne propose pas de suite d'API spécialisées par tâche de perception (pas de pendant direct à Document AI/Vision AI ou Textract/Rekognition) — le même catalogue **AI Endpoints** (ci-dessus) couvre ces besoins via des modèles génériques :

:::compare
- **Speech-to-Text** : Whisper (large-v3, large-v3-turbo) disponible dans le catalogue AI Endpoints — équivalent OVHcloud de Speech-to-Text/Transcribe
- **OCR / compréhension de document** : pas de service dédié — se fait via un modèle vision-langage du catalogue (ex: Qwen 2.5 VL) plutôt qu'une API spécialisée comme Document AI/Textract
- **Vision par ordinateur (labellisation, détection d'objets)** : pas d'équivalent trouvé — même limite que l'OCR ci-dessus, à combler via un modèle vision-langage générique du catalogue
:::

> [!TIP]
> 👉 OVHcloud mise sur un catalogue **unique** de modèles génériques (texte, vision, audio) plutôt que sur des API spécialisées par tâche — plus simple à maintenir pour eux, mais moins clé-en-main pour un besoin de perception précis (facture, image) qu'un service dédié comme Document AI/Textract.

> [!TIP]
> 👉 L'argument différenciant d'OVHcloud n'est pas la richesse fonctionnelle mais la **souveraineté numérique** (données hébergées en Europe, hors Cloud Act américain) — pertinent pour des projets IA soumis à des contraintes réglementaires (RGPD, secteur public, santé...).
