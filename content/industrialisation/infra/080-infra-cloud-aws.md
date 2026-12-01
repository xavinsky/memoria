---
title: AWS
subgroup: Cloud
---

:::category Données & Analytics {#cat-aws-data}
stocker, interroger et gouverner la donnée **en amont** d'un modèle.
:::

:::compare
- **Amazon Redshift** : data warehouse managé interrogé en SQL — équivalent AWS de BigQuery — [doc officielle](https://docs.aws.amazon.com/redshift/)
- **Redshift ML** : entraîne un modèle ML **directement** en SQL sur des données déjà dans Redshift — équivalent AWS de BigQuery ML — [doc officielle](https://docs.aws.amazon.com/redshift/latest/dg/machine_learning.html)
- **Amazon Athena** : requêtage SQL serverless directement sur des fichiers S3, sans charger dans un warehouse — complète Redshift ; pas d'équivalent GCP aussi net (le plus proche : BigQuery en mode tables externes) — [doc officielle](https://docs.aws.amazon.com/athena/)
- **Amazon EMR** : clusters Spark/Hadoop managés — équivalent AWS de Managed Service for Apache Spark — [doc officielle](https://docs.aws.amazon.com/emr/)
- **AWS Glue** : ETL managé (jobs Spark serverless) + Glue Data Catalog (métadonnées) — équivalent AWS combiné de Dataflow (ETL) et d'une partie de Knowledge Catalog (catalogue) — [doc officielle](https://docs.aws.amazon.com/glue/)
- **AWS Lake Formation** : gouvernance et permissions fines sur un data lake S3/Glue Catalog — équivalent AWS de Knowledge Catalog côté gouvernance — [doc officielle](https://docs.aws.amazon.com/lake-formation/)
:::

> [!TIP]
> 👉 **[Amazon MWAA](https://docs.aws.amazon.com/mwaa/)** (Managed Workflows for Apache Airflow) orchestre ces briques entre elles — équivalent AWS de Managed Service for Apache Airflow.

---

:::category Plateforme MLOps & Compute {#cat-aws-mlops}
entraîner, déployer et monitorer **vos** modèles.
:::

:::compare
- **Amazon SageMaker AI** : plateforme managée qui centralise tout le cycle de vie ML — training, hosting/serving, Model Registry, pipelines — équivalent AWS de [Gemini Enterprise Agent Platform](#infra-cloud-gcp) ; anciennement « Amazon SageMaker », nom qui désigne maintenant l'environnement unifié (cf. ci-dessous) — [doc officielle](https://docs.aws.amazon.com/sagemaker/)
- **Amazon SageMaker (Unified Studio)** : environnement de développement **unifié** qui regroupe Redshift/Athena/EMR/Glue/MWAA/Bedrock/SageMaker AI dans **une** seule interface — porte maintenant le nom "SageMaker" tout court ; pas d'équivalent GCP aussi intégré (le plus proche : BigQuery Studio, plus limité) — [doc officielle](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/what-is-sagemaker-unified-studio.html)
:::

👉 Plusieurs niveaux d'accès au calcul GPU/accélérateur IA, du plus géré au plus bas niveau :

:::compare
- **EC2 + GPU** : instances à la demande avec GPU NVIDIA attaché — famille **P** (de P4d, GPU A100, à P6, GPU Blackwell B200 / B300) pour l'entraînement lourd, famille **G** (G5 à G7e, GPU plus abordables) pour l'inférence — équivalent AWS de Compute Engine + GPU — [doc officielle](https://docs.aws.amazon.com/ec2/)
- **EC2 Trn/Inf (AWS Neuron)** : instances avec les accélérateurs propriétaires AWS — **Trainium** (entraînement, Trn) et **Inferentia** (inférence, Inf) — équivalent AWS du TPU — [doc officielle](https://awsdocs-neuron.readthedocs-hosted.com/en/latest/about-neuron/what-is-neuron.html)
- **Amazon EKS** : déploie du training/inference distribué dans un cluster Kubernetes — équivalent AWS de GKE — [doc officielle](https://docs.aws.amazon.com/eks/)
:::

> [!TIP]
> 👉 Trainium/Inferentia sont une alternative moins chère au GPU NVIDIA mais, comme le TPU chez GCP, avec un écosystème logiciel plus restreint (SDK **AWS Neuron** dédié).

:::compare
- **Amazon OpenSearch Service (moteur vectoriel)** : base vectorielle managée — équivalent AWS de Vector Search, pour un RAG (cf. [Vector Databases & recherche avancée](#aieng-rag-vectordb-strategies), page AI Engineering) — [doc officielle](https://docs.aws.amazon.com/opensearch-service/)
- **SageMaker Feature Store** : feature store managé — équivalent AWS d'Agent Platform Feature Store/Feast (cf. [Feature Store](#mlops-feature-store), page MLOps) — [doc officielle](https://docs.aws.amazon.com/sagemaker/latest/dg/feature-store.html)
:::

---

:::category Modèles & Agents {#cat-aws-models-agents}
partir d'un modèle/agent **déjà** construit plutôt que de zéro.
:::

:::compare
- **Amazon Bedrock** : catalogue de modèles pré-entraînés managés (Anthropic Claude, Meta Llama, Mistral, Amazon Nova/Titan...) — équivalent AWS de Model Garden — [doc officielle](https://docs.aws.amazon.com/bedrock/)
:::

> [!TIP]
> 👉 La construction d'agents passe par **[Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)** (équivalent AWS d'Agent Studio/ADK) et le RAG managé par **[Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)** — cf. [Agents LLM](#aieng-agents), page AI Engineering, pour le pattern générique.

---

:::category APIs IA pré-entraînées {#cat-aws-apis}
appeler un modèle **déjà** entraîné par AWS pour une tâche standard (perception).
:::

:::compare
- **Amazon Textract** : OCR + extraction structurée de documents — équivalent AWS de Document AI — [doc officielle](https://docs.aws.amazon.com/textract/)
- **Amazon Transcribe** : reconnaissance vocale managée (audio → texte) — équivalent AWS de Speech-to-Text — [doc officielle](https://docs.aws.amazon.com/transcribe/)
- **Amazon Rekognition** : vision par ordinateur managée — équivalent AWS de Vision AI — [doc officielle](https://docs.aws.amazon.com/rekognition/)
- **Amazon Comprehend** : analyse de texte managée (sentiment, entités, classification) — équivalent AWS de Natural Language AI (côté GCP, Gemini couvre les mêmes tâches avec plus de souplesse ; l'API reste intéressante sur de gros volumes de textes courts) — [doc officielle](https://docs.aws.amazon.com/comprehend/)
- **Amazon Polly** : synthèse vocale managée (texte → audio) — équivalent AWS de Text-to-Speech — [doc officielle](https://docs.aws.amazon.com/polly/)
:::

> [!TIP]
> 👉 Ces 5 API sont des modèles **déjà** entraînés par AWS, appelés via API — pas de training/fine-tuning à faire, à l'opposé de la plateforme MLOps ci-dessus (qui entraîne/héberge **vos** modèles). Bon réflexe : les essayer en premier pour un besoin standard (facture, image, audio, texte) avant d'envisager d'entraîner un modèle custom.
