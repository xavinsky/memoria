---
title: GCP
subgroup: Cloud
---

Correspondance entre un besoin et le produit Google Cloud. Chaque produit renvoie à sa fiche dans [MemorIA GCP](https://tekio.org/memoria-gcp/), qui le décrit.

:::category Données & Analytics {#cat-gcp-data}
stocker, interroger et gouverner la donnée **en amont** d'un modèle.
:::

| Besoin | Produit GCP | Ancien nom, repère |
|---|---|---|
| Entrepôt SQL | [BigQuery](https://tekio.org/memoria-gcp/bigquery.html) |  |
| Modèle entraîné en SQL | [BigQuery ML](https://tekio.org/memoria-gcp/bigquery-ml.html) |  |
| Spark / Hadoop managé | [Managed Service for Apache Spark](https://tekio.org/memoria-gcp/managed-service-for-apache-spark.html) | Dataproc |
| Pipelines Apache Beam, flux et lots | [Dataflow](https://tekio.org/memoria-gcp/dataflow.html) |  |
| Messagerie, entrée d'un flux | [Pub/Sub](https://tekio.org/memoria-gcp/pubsub.html) |  |
| ETL sans code | [Cloud Data Fusion](https://tekio.org/memoria-gcp/cloud-data-fusion.html) |  |
| Orchestration (Airflow) | [Managed Service for Apache Airflow](https://tekio.org/memoria-gcp/managed-service-for-apache-airflow.html) | Cloud Composer |
| Tables ouvertes sur le data lake | [Lakehouse](https://tekio.org/memoria-gcp/lakehouse.html) | BigLake |
| Catalogue, qualité, lignage | [Knowledge Catalog](https://tekio.org/memoria-gcp/knowledge-catalog.html) | Dataplex |
| Partage de datasets | [BigQuery sharing](https://tekio.org/memoria-gcp/partager-des-donnees.html) | Analytics Hub |
| Suite BI avec modèle sémantique | [Looker](https://tekio.org/memoria-gcp/looker.html) |  |
| Tableaux de bord gratuits | [Data Studio](https://tekio.org/memoria-gcp/data-studio.html) | Looker Studio |

---

:::category Plateforme MLOps & Compute {#cat-gcp-mlops}
entraîner, déployer et monitorer **vos** modèles.
:::

| Besoin | Produit GCP | Ancien nom, repère |
|---|---|---|
| Cycle de vie ML : entraînement, registry, serving, pipelines | [Gemini platform](https://tekio.org/memoria-gcp/gemini-enterprise-agent-platform.html) | Vertex AI, Gemini Enterprise Agent Platform |
| Notebooks managés | [Workbench de Gemini platform, Colab Enterprise](https://tekio.org/memoria-gcp/gemini-enterprise-agent-platform.html) | Vertex AI Workbench, Agent Platform Workbench |
| Feature store | [Feature store de Gemini platform](https://tekio.org/memoria-gcp/mlops.html) | Vertex AI Feature Store, Agent Platform Feature Store, équivalent de [Feast](#mlops-feature-store) |
| Base vectorielle pour un RAG | [Vector search, Agent retrieval](https://tekio.org/memoria-gcp/rag.html) | Vertex AI Vector Search, cf. [Vector Databases](#aieng-rag-vectordb-strategies) |
| VM avec GPU | [Compute Engine](https://tekio.org/memoria-gcp/compute-engine.html) + [Cloud GPUs](https://tekio.org/memoria-gcp/cloud-gpus.html) |  |
| Accélérateur propre à Google | [Cloud TPU](https://tekio.org/memoria-gcp/cloud-tpu.html) | surtout JAX et TensorFlow |
| GPU / TPU orchestrés par Kubernetes | [Google Kubernetes Engine](https://tekio.org/memoria-gcp/gke.html) |  |
| Job par lots sans infrastructure | [Batch](https://tekio.org/memoria-gcp/batch.html) |  |
| Features en ligne à faible latence | [Bigtable](https://tekio.org/memoria-gcp/bigtable.html) |  |

> [!TIP]
> **[SkyPilot](https://docs.skypilot.ai/en/latest/docs/)** (logiciel libre, multi-cloud) lance un job sur ces accélérateurs sans écrire l'orchestration à la main.

---

:::category Modèles & Agents {#cat-gcp-models-agents}
partir d'un modèle/agent **déjà** construit plutôt que de zéro.
:::

| Besoin | Produit GCP | Ancien nom, repère |
|---|---|---|
| Catalogue de modèles | [Model garden](https://tekio.org/memoria-gcp/model-garden.html) | Vertex AI Model Garden |
| Construire un agent | [ADK, Studio de Gemini platform](https://tekio.org/memoria-gcp/construire-un-agent.html) | Agent Studio, cf. [Agents LLM](#aieng-agents) |
| Faire communiquer des agents et des outils | [MCP et A2A](https://tekio.org/memoria-gcp/protocoles-mcp-a2a.html) |  |

---

:::category APIs IA pré-entraînées {#cat-gcp-apis}
appeler un modèle **déjà** entraîné par Google pour une tâche standard.
:::

| Besoin | Produit GCP | Ancien nom, repère |
|---|---|---|
| Extraction de documents (OCR structuré) | [Document AI](https://tekio.org/memoria-gcp/document-ai.html) |  |
| Audio → texte | [Speech-to-Text](https://tekio.org/memoria-gcp/speech-to-text.html) |  |
| Texte → audio | [Text-to-Speech](https://tekio.org/memoria-gcp/text-to-speech.html) |  |
| Vision par ordinateur | [Vision AI](https://tekio.org/memoria-gcp/vision-ai.html) |  |
| Analyse de texte | [Natural Language AI](https://tekio.org/memoria-gcp/natural-language-ai.html) | déconseillé au profit de Gemini, sauf gros volumes de textes courts |
| Traduction | [Translation AI](https://tekio.org/memoria-gcp/translation-ai.html) |  |

> [!TIP]
> Ces API s'appellent sans entraîner de modèle : les essayer pour un besoin standard (facture, image, audio) avant d'envisager un modèle sur mesure.
