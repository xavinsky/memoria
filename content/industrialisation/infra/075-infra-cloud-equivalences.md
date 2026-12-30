---
title: Équivalences multi-cloud
subgroup: Cloud
---

Une ligne par besoin, une colonne par fournisseur. Détail de chacun : [GCP](#infra-cloud-gcp), [AWS](#infra-cloud-aws), [Azure](#infra-cloud-azure), [OVHcloud](#infra-cloud-ovh), [Scaleway](#infra-cloud-scaleway). OVHcloud et Scaleway sont des fournisseurs européens (français). « — » : pas d'équivalent managé trouvé (au 1er décembre 2026).

| Besoin | GCP | AWS | Azure | OVHcloud | Scaleway |
|---|---|---|---|---|---|
| Stockage objet | [Cloud Storage](https://tekio.org/memoria-gcp/cloud-storage.html) | S3 | Blob Storage | Object Storage | [Object Storage](https://tekio.org/memoria-scaleway/object-storage.html) |
| Entrepôt, analytique SQL | [BigQuery](https://tekio.org/memoria-gcp/bigquery.html) | Redshift, Athena | Fabric | Data Platform | [Data Warehouse for ClickHouse](https://tekio.org/memoria-scaleway/data-warehouse.html) |
| Spark managé | [Managed Service for Apache Spark](https://tekio.org/memoria-gcp/managed-service-for-apache-spark.html) | EMR | Databricks | Data Processing | [Clusters for Apache Spark](https://tekio.org/memoria-scaleway/spark.html) |
| Orchestration de pipelines | [Managed Service for Apache Airflow](https://tekio.org/memoria-gcp/managed-service-for-apache-airflow.html) | MWAA | Data Factory | — | [Data Orchestrator](https://tekio.org/memoria-scaleway/data-orchestrator.html) (bêta) |
| ML en SQL | [BigQuery ML](https://tekio.org/memoria-gcp/bigquery-ml.html) | Redshift ML | — | — | — |
| Plateforme MLOps | [Gemini platform](https://tekio.org/memoria-gcp/gemini-enterprise-agent-platform.html) | SageMaker AI | Azure Machine Learning | AI Training, AI Deploy | — |
| Notebooks managés | [Workbench, Colab Enterprise](https://tekio.org/memoria-gcp/gemini-enterprise-agent-platform.html) | SageMaker | Azure Machine Learning | AI Notebooks | JupyterLab des [clusters Spark](https://tekio.org/memoria-scaleway/spark.html) |
| Instances GPU | [Compute Engine](https://tekio.org/memoria-gcp/compute-engine.html) | EC2 (P, G) | VM NC, ND | Instances GPU | [GPU Instances](https://tekio.org/memoria-scaleway/gpu-instances.html) |
| Accélérateur propre | [Cloud TPU](https://tekio.org/memoria-gcp/cloud-tpu.html) | Trainium, Inferentia | — | — | — |
| Kubernetes managé | [GKE](https://tekio.org/memoria-gcp/gke.html) | EKS | AKS | Managed Kubernetes | [Kubernetes Kapsule](https://tekio.org/memoria-scaleway/kapsule.html) |
| Modèles prêts à appeler | [Model garden](https://tekio.org/memoria-gcp/model-garden.html) | Bedrock | Microsoft Foundry | AI Endpoints | [Generative APIs](https://tekio.org/memoria-scaleway/generative-apis.html) |
| Construire des agents | [ADK, Studio de Gemini platform](https://tekio.org/memoria-gcp/construire-un-agent.html) | Bedrock AgentCore | Foundry Agent Service | AI Agents (alpha) | — |
| Base vectorielle | [Vector search](https://tekio.org/memoria-gcp/rag.html) | OpenSearch Service | Foundry IQ (AI Search) | Managed OpenSearch | [PostgreSQL](https://tekio.org/memoria-scaleway/postgresql-mysql.html) (pgvector), [OpenSearch](https://tekio.org/memoria-scaleway/opensearch.html) |
| Feature store | [Feature store de Gemini platform](https://tekio.org/memoria-gcp/mlops.html) | SageMaker Feature Store | Azure ML feature store | — | — |
| Documents (OCR) | [Document AI](https://tekio.org/memoria-gcp/document-ai.html) | Textract | Document Intelligence | modèle vision (AI Endpoints) | modèle OCR ([Generative APIs](https://tekio.org/memoria-scaleway/generative-apis.html)) |
| Audio → texte | [Speech-to-Text](https://tekio.org/memoria-gcp/speech-to-text.html) | Transcribe | Azure Speech | Whisper (AI Endpoints) | Whisper ([Generative APIs](https://tekio.org/memoria-scaleway/generative-apis.html)) |
| Texte → audio | [Text-to-Speech](https://tekio.org/memoria-gcp/text-to-speech.html) | Polly | Azure Speech | voix NVIDIA Riva, sans le français (AI Endpoints) | — |

> [!WARNING]
> Deux produits sur une même ligne couvrent le même besoin, pas les mêmes fonctions : comparer les limites, les régions et les garanties avant de transposer une architecture.

> [!TIP]
> Critère propre aux fournisseurs européens : l'hébergement en Europe par une entreprise de droit européen (**souveraineté**), à mettre en regard d'un catalogue plus resserré.
