---
title: Scaleway
subgroup: Cloud
---

**Scaleway** est, comme [OVHcloud](#infra-cloud-ovh), un acteur européen (français), au catalogue IA plus resserré que celui des 3 hyperscalers ([GCP](#infra-cloud-gcp), [AWS](#infra-cloud-aws), [Azure](#infra-cloud-azure)). Équivalences GCP indiquées quand elles existent, sinon signalé explicitement (au 1er décembre 2026). Chaque produit renvoie à sa fiche dans [MemorIA Scaleway](https://tekio.org/memoria-scaleway/), qui le décrit.

:::category Données & Analytics {#cat-scaleway-data}
stocker, interroger et préparer la donnée **en amont** d'un modèle.
:::

:::compare
- **[Object Storage](https://tekio.org/memoria-scaleway/object-storage.html)** : stockage objet — équivalent Scaleway de Cloud Storage/S3 — [doc officielle](https://www.scaleway.com/en/docs/object-storage/concepts/understanding-object-storage/)
- **[Data Warehouse for ClickHouse®](https://tekio.org/memoria-scaleway/data-warehouse.html)** : entrepôt analytique ClickHouse managé — équivalent **partiel** de BigQuery, sur un moteur open-source — [doc officielle](https://www.scaleway.com/en/docs/data-warehouse/concepts/)
- **[Clusters for Apache Spark™](https://tekio.org/memoria-scaleway/spark.html)** : cluster Spark managé, sur CPU ou GPU, avec un notebook JupyterLab en option — équivalent de Managed Service for Apache Spark/EMR — [doc officielle](https://www.scaleway.com/en/docs/apache-spark/concepts/)
- **[Data Orchestrator](https://tekio.org/memoria-scaleway/data-orchestrator.html) (bêta publique)** : enchaîne et planifie des workflows qui lancent des Serverless Jobs, Functions, Containers et des appels HTTP — équivalent **partiel** de Managed Service for Apache Airflow/MWAA — [doc officielle](https://www.scaleway.com/en/docs/data-orchestrator/concepts/)
:::

> [!TIP]
> Pas d'équivalent trouvé chez Scaleway pour **BigQuery ML** (entraîner un modèle en SQL) ni pour un **Feature Store** managé (cf. Feast en open-source, [Feature Store](#mlops-feature-store)).

---

:::category Plateforme MLOps & Compute {#cat-scaleway-mlops}
entraîner, déployer et monitorer **vos** modèles.
:::

Pas de plateforme MLOps intégrée trouvée (suivi d'expériences, entraînement managé, registre de modèles) : l'entraînement se monte soi-même sur les briques de calcul.

:::compare
- **[GPU Instances](https://tekio.org/memoria-scaleway/gpu-instances.html)** : GPU NVIDIA à la demande (L4, L40S, H100, B300) — équivalent Scaleway de Compute Engine/EC2 + GPU — [doc officielle](https://www.scaleway.com/en/docs/gpu/reference-content/choosing-gpu-instance-type/)
- **[Kubernetes Kapsule](https://tekio.org/memoria-scaleway/kapsule.html)** : Kubernetes managé — équivalent de GKE/EKS ; **[Kosmos](https://tekio.org/memoria-scaleway/kosmos.html)** rattache à un même plan de contrôle des machines d'autres fournisseurs — [doc officielle](https://www.scaleway.com/en/docs/kubernetes/concepts/)
:::

> [!TIP]
> Pas d'accélérateur IA propriétaire (aucun équivalent au TPU ou à Trainium) : uniquement des GPU NVIDIA.

---

:::category Modèles & Agents {#cat-scaleway-models-agents}
partir d'un modèle **déjà** construit plutôt que de zéro.
:::

:::compare
- **[Generative APIs, serverless](https://tekio.org/memoria-scaleway/generative-apis.html)** : modèles à poids ouverts appelés par une API compatible OpenAI, payés à l'usage (Qwen, DeepSeek, GLM, Mistral, gpt-oss, Gemma...) — équivalent de Model garden/Bedrock — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/supported-models/)
- **[Generative APIs, déploiement dédié](https://tekio.org/memoria-scaleway/generative-apis-dedicated.html)** : le même type de modèle sur des GPU réservés ; l'import d'un modèle depuis Hugging Face est en bêta — équivalent **partiel** du serving d'une plateforme MLOps — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/deployments/create-deployment/)
:::

Pour un **RAG** :

:::compare
- **Embeddings** : modèles servis par [Generative APIs](https://tekio.org/memoria-scaleway/generative-apis.html) (ex : Qwen3-Embedding) — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/query-embedding-models/)
- **[PostgreSQL managé](https://tekio.org/memoria-scaleway/postgresql-mysql.html) + pgvector** : recherche par similarité dans la base relationnelle — équivalent **partiel** de Vector search — [doc officielle](https://www.scaleway.com/en/docs/managed-databases-for-postgresql-and-mysql/reference-content/postgresql-extensions/)
:::

> [!TIP]
> Pas de service managé de construction d'agents trouvé : l'appel d'outils passe par Generative APIs, et l'agent s'écrit avec un framework comme LangGraph (cf. [Agents LLM](#aieng-agents)).

---

:::category APIs IA pré-entraînées {#cat-scaleway-apis}
appeler un modèle **déjà** entraîné pour une tâche standard (perception).
:::

Pas de suite d'API spécialisées par tâche (pas de pendant direct à Document AI/Textract ou Vision AI/Rekognition) : ces besoins passent par les modèles de **[Generative APIs](https://tekio.org/memoria-scaleway/generative-apis.html)**.

:::compare
- **Speech-to-Text** : Whisper (large-v3) — équivalent de Speech-to-Text/Transcribe — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/query-audio-models/)
- **OCR** : modèle dédié (LightOnOCR) — équivalent **partiel** de Document AI/Textract, qui extraient aussi des champs structurés — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/query-ocr-models/)
- **Images** : modèles vision-langage du catalogue, par la même API — [doc officielle](https://www.scaleway.com/en/docs/generative-apis/model-capabilities/query-vision-models/)
- **Text-to-Speech** : pas d'équivalent trouvé
:::

> [!TIP]
> Comme pour OVHcloud, l'argument différenciant est la **souveraineté numérique** : hébergement en Europe par une entreprise européenne, à mettre en regard d'un catalogue plus resserré.
