---
title: Bienvenue sur MemorIA
intro: "Aide-mémoire en français pour comprendre la modélisation IA et la mettre en œuvre, du choix d'un modèle à sa mise en production. Des rappels condensés, pas un cours : chaque notion tient en une carte et renvoie vers celles dont elle dépend."
---

## Modéliser, c'est quoi ?

Un **modèle** est une **fonction** apprise à partir d'exemples plutôt qu'écrite à la main : un **algorithme** l'ajuste sur des données pendant l'**entraînement**, puis elle transforme une entrée nouvelle en prédiction, classification ou génération. On y recourt quand la relation entrée → sortie est trop complexe pour être codée explicitement, mais qu'on dispose de données pour l'apprendre. Détail : [Qu'est-ce que la Modélisation](#intro-overview).

:::compare
- **Machine Learning** : modèles statistiques sur données tabulaires — régressions, arbres, SVM, clustering
- **Deep Learning** : réseaux de neurones sur données brutes — image, texte, audio, jusqu'aux LLM
- **Reinforcement Learning** : un agent apprend par essai-erreur à maximiser une récompense
:::

## Comment on modélise

Le même enchaînement vaut quelle que soit la famille de modèle ; chaque étape renvoie vers les cartes qui la détaillent.

::::derivation {start=1}

:::step Poser le problème

Type de tâche (régression, classification, clustering, génération...) et famille de modèle : [ML, DL ou RL ?](#intro-ml-dl-choice). Fixer dès le départ la métrique qui dira si le modèle est bon : [Choisir sa métrique](#ml-choose-metric).

:::

:::step Explorer et préparer les données

Nettoyage, imputation, encodage, scaling, découpage train/test, sans laisser fuiter d'information du test vers l'entraînement : [Workflow ML](#ml-lifecycle), [Data Leakage](#ml-data-leakage-concept).

:::

:::step Établir une baseline

Un modèle trivial sert de point de comparaison avant de complexifier : [Baseline](#ml-baseline-concept).

:::

:::step Choisir et entraîner un modèle

[Choisir son modèle](#ml-model-selection) en ML, [Choisir son architecture](#dl-model-selection) en DL. L'entraînement minimise une loss par descente de gradient : [Que fait .fit() ?](#ml-fit-hood).

:::

:::step Évaluer, diagnostiquer, régler

Cross-validation, compromis biais/variance, analyse des erreurs, recherche d'hyperparamètres : [Cross-Validation](#ml-cross-validation-concept), [Bias/Variance](#ml-bias-variance), [Model Tuning](#ml-model-tuning).

:::

:::step Industrialiser

Suivre les expériences, déployer, optimiser l'inférence, surveiller la dérive en production : [Tracking d'expériences](#mlops-experiment-tracking), [Data Drift vs Concept Drift](#infra-drift).

:::

::::

## Par où commencer

| Profil | Parcours de lecture |
|---|---|
| Je découvre le ML | [Qu'est-ce que la modélisation](#intro-overview) → [ML, DL ou RL ?](#intro-ml-dl-choice) → [Workflow ML](#ml-lifecycle) → [Baseline](#ml-baseline-concept) → [Choisir sa métrique](#ml-choose-metric) → [Cross-Validation](#ml-cross-validation-concept) → [Bias/Variance](#ml-bias-variance) |
| Je viens du ML et passe aux LLM | [Pourquoi les Transformers](#dl-transformer-why) → [Attention](#dl-transformer-attention) → [Tokenization](#dl-tokenization) → [Choisir un LLM](#aieng-llm-choice) → [Pourquoi le RAG](#aieng-rag-why) → [Tool Calling](#aieng-tool-calling) → [Évaluer un LLM ou un agent](#aieng-llm-evaluation-agents) → [Prompt injection](#aisec-prompt-injection) |
| Je prépare une mise en production | [Tracking d'expériences](#mlops-experiment-tracking) → [CI/CD](#mlops-cicd) → [Servir un modèle](#mlops-model-serving) → [Coût d'un projet IA](#infra-cost) → [Data Drift vs Concept Drift](#infra-drift) → [Suivi d'un LLM](#mlops-llm-monitoring) → [AI Act & RGPD](#aisec-ai-act-rgpd) |

## Ce que contient le site

| Onglet | Contenu | Quand l'ouvrir |
|---|---|---|
| [Modélisation](#modelisation) | Machine Learning, Deep Learning, Reinforcement Learning : algorithmes, architectures, entraînement, métriques | comprendre comment un modèle se construit et se choisit |
| [Maths](#maths) | statistiques, probabilités, inférence, algèbre linéaire, régression, signal | retrouver la fondation mathématique d'une notion |
| [Industrialisation](#industrialisation) | LLM, RAG, agents, sécurité des modèles, MLOps, infrastructure et GPU | utiliser, déployer et surveiller un modèle entraîné |
| [Code](#code) | générateur de squelette Python d'un projet ML/DL/Time Series | démarrer un notebook à partir de quelques choix |
| [Syntaxes](#syntaxes) | appels de fonctions par librairie : NumPy, Pandas, Scikit-learn, Keras, LangChain... | copier la bonne syntaxe |
| [Lexique](#lexique) | glossaire des termes et sigles, chacun lié à sa carte | une définition en une phrase |
| [Refs](#references) | documentation officielle, cheat sheets, articles, sources de données | aller plus loin |

Python, SQL, Linux et le cloud sont supposés connus : seules leurs spécificités liées à l'IA sont traitées.

## Comment s'en servir

- **Recherche** sur tout le site depuis le champ en haut à droite (touche `/`), y compris le Lexique.
- **Liens croisés** : une carte renvoie vers les notions qu'elle utilise, d'un onglet à l'autre.
- **Menu latéral** masquable (touche `M`), zoom et thème clair/sombre réglables.
