---
title: Choisir son modèle
subgroup: Concepts Modèles
---

Partir de **ce qu'on veut obtenir**, puis essayer le modèle le plus simple qui convient. Le menu « Modèles » range les mêmes modèles par famille, pour comprendre leur fonctionnement.

:::category Partir de l'usage {#cat-usage}
un besoin concret, le type de problème qu'il pose, et par quoi commencer.
:::

| Besoin | Type de problème | Essayer d'abord | Si insuffisant |
|---|---|---|---|
| Prédire le départ d'un client, accorder un crédit, détecter un défaut connu | [Classification](#cat-classification) | [[P:LogisticRegression\|Régression logistique\|ml-logistic-regression]] | boosting ([[NP:HistGradientBoostingClassifier\|HistGradientBoosting\|ml-ensemble-methods]]) |
| Estimer un prix, une durée, une consommation | [Régression](#cat-regression) | [[P:Ridge\|Régression linéaire régularisée\|ml-regularization]] | boosting ([[NP:HistGradientBoostingRegressor\|HistGradientBoosting\|ml-ensemble-methods]]) |
| Prévoir les ventes ou la fréquentation des prochains mois | [Séries temporelles](#cat-ts) | [[P:ARIMA\|ARIMA, SARIMA\|ml-ts-arima]] | [[P:SARIMAX\|SARIMAX\|ml-ts-arima]] avec des variables externes |
| Repérer une fraude, une panne, une intrusion sans exemples étiquetés | [Anomalies](#cat-anomalies) | [[NP:IsolationForest\|Isolation Forest\|ml-anomaly-detection]] | [[NP:LocalOutlierFactor\|Local Outlier Factor\|ml-anomaly-detection]] |
| Recommander des produits, des films, des articles | [Recommandation](#cat-reco) | [[NP:NearestNeighbors\|Plus proches voisins (similarité cosinus)\|ml-recommender-systems]] | [[P:ALS\|Factorisation de matrice\|ml-recommender-systems]], [approche hybride](#ml-recommender-systems) |
| Segmenter des clients sans catégories connues | [Clustering](#cat-clustering) | [[P:KMeans\|K-Means\|ml-kmeans]] | [clustering hiérarchique](#ml-hierarchical-clustering), [[NP:HDBSCAN\|HDBSCAN\|ml-dbscan]] |
| Classer des messages, des avis, des tickets | [Classification](#cat-classification) de texte | [TF-IDF](#ml-nlp-vectorizing) puis [[P:LogisticRegression\|régression logistique\|ml-logistic-regression]] ou [[P:MultinomialNB\|Naive Bayes\|ml-nlp-naive-bayes]] | modèle pré-entraîné ([Transformers](#dl-transformer-families)) |
| Découvrir les thèmes d'un ensemble de documents | [Clustering](#cat-clustering) de texte | [[P:LatentDirichletAllocation\|LDA\|ml-nlp-lda]] | [[P:NMF]] |
| Voir en 2D des données à nombreuses colonnes | [Réduction de dimension](#cat-reddim) | [[P:PCA\|PCA\|ml-pca]] | [[NP:TSNE\|t-SNE\|ml-tsne-umap]], [[NP:UMAP\|UMAP\|ml-tsne-umap]] |
| Justifier chaque décision devant un métier ou un régulateur | contrainte, en plus du problème | modèle linéaire ou [[NP:DecisionTreeClassifier\|arbre peu profond\|ml-decision-tree]] | un modèle plus fort, avec des [outils d'explicabilité](#ml-explainability) |

---

:::category Partir des données {#cat-donnees}
l'arbre et les tableaux : le type de la cible, puis la taille du jeu de données.
:::

![](../../diagrams/ml-model-selection-1.svg)

> [!TIP]
> Les tableaux Classification, Régression, Clustering et Réduction de dimension suivent la [carte de choix de scikit-learn](https://scikit-learn.org/stable/machine_learning_map.html). **Sur données tabulaires**, un gradient boosting (`HistGradientBoosting*`, LightGBM, XGBoost — cf. [Ensemble Methods](#ml-ensemble-methods)) est un choix fort à essayer d'emblée, après le modèle linéaire de référence.

:::category Classification {#cat-classification}
prédire une catégorie parmi un nombre fini de classes connues : target discrète, labels disponibles.
:::

| Échantillons | Données textuelles ? | Modèle(s) à essayer d'abord | Si insuffisant |
|---|---|---|---|
| <100K | Oui | [[P:MultinomialNB\|Naive Bayes\|ml-nlp-naive-bayes]] | \- |
| <100K | Non | [[P:LogisticRegression\|Régression logistique\|ml-logistic-regression]] / [[P:LinearSVC\|SVM linéaire]] | [[NP:KNeighborsClassifier\|KNN\|ml-knn]] → [[NP:DecisionTreeClassifier\|Arbre de décision\|ml-decision-tree]] → [[NP:RandomForestClassifier\|Random Forest\|ml-ensemble-methods]] → boosting ([[NP:HistGradientBoostingClassifier\|HistGradientBoosting\|ml-ensemble-methods]]) / [[NP:SVC\|SVM à noyau\|ml-svm-kernels]] |
| ≥100K | \- | [[P:SGDClassifier\|SGD linéaire\|ml-solvers]] | [[P:Nystroem\|Approximation de kernel]] |

---

:::category Régression {#cat-regression}
prédire une quantité continue : target numérique, labels disponibles.
:::

| Échantillons | Peu de features vraiment importantes ? | Modèle(s) à essayer d'abord | Si insuffisant |
|---|---|---|---|
| <100K | Oui | [[P:Lasso\|Régularisation L1\|ml-regularization]] / [[P:ElasticNet\|Régularisation L1+L2\|ml-regularization]] | \- |
| <100K | Non | [[P:LinearRegression\|Régression linéaire (OLS)\|ml-linear-regression]] / [[P:Ridge\|Régularisation L2\|ml-regularization]] / [[P:SVR(kernel='linear')\|SVM linéaire\|ml-svm-margin]] | [[NP:DecisionTreeRegressor\|Arbre de décision\|ml-decision-tree]] → [[NP:SVR(kernel='rbf')\|SVM à noyau\|ml-svm-margin]] / [[NP:RandomForestRegressor\|Random Forest\|ml-ensemble-methods]] → boosting ([[NP:HistGradientBoostingRegressor\|HistGradientBoosting\|ml-ensemble-methods]]) / [[NP:KNeighborsRegressor\|KNN\|ml-knn]] |
| ≥100K | \- | [[P:SGDRegressor\|SGD linéaire\|ml-solvers]] | \- |

> [!TIP]
> **Au-delà de Random Forest** ([Méthodes d'ensemble](#ml-ensemble-methods)), en classification comme en régression : boosting avec [[NP:AdaBoostClassifier|AdaBoost|ml-ensemble-methods]], [[NP:GradientBoostingClassifier|Gradient Boosting|ml-ensemble-methods]], [[NP:XGBRegressor|XGBoost|ml-ensemble-methods]], LightGBM ou CatBoost ; [[NP:BaggingClassifier|Bagging|ml-ensemble-methods]] de n'importe quel modèle ; [[NP:VotingClassifier|Voting|ml-ensemble-methods]] ou [[NP:StackingClassifier|Stacking|ml-ensemble-methods]] pour combiner plusieurs modèles. Plus de trois classes avec un modèle binaire : [One-vs-Rest ou One-vs-One](#ml-multiclass-strategies).

---

:::category Clustering {#cat-clustering}
regrouper des observations similaires entre elles, **sans** target/labels connus au départ.
:::

| Nb catégories connu ? | Échantillons | Modèle(s) à essayer d'abord | Si insuffisant |
|---|---|---|---|
| Oui | <10K | [[P:KMeans\|K-Means\|ml-kmeans]] | [[NP:SpectralClustering\|Clustering spectral]] / [[P:GaussianMixture\|Mélange de gaussiennes]] |
| Oui | ≥10K | [[P:MiniBatchKMeans\|K-Means (mini-batch)]] | \- |
| Non | <10K | [[NP:MeanShift\|Mean Shift]] / [[NP:BayesianGaussianMixture\|Mélange de gaussiennes bayésien]] | \- |
| Non | ≥10K | \- | cas difficile — pas de recommandation directe |
| Non, formes quelconques ou points isolés à écarter | selon la mémoire | [[NP:HDBSCAN\|HDBSCAN\|ml-dbscan]] | [[NP:DBSCAN\|DBSCAN\|ml-dbscan]] |
| Au choix, après lecture d'un dendrogramme | petit | [[NP:AgglomerativeClustering\|Clustering hiérarchique\|ml-hierarchical-clustering]] | \- |

---

:::category Réduction de dimension {#cat-reddim}
compresser le nombre de features (visualiser en 2D/3D, accélérer un modèle en aval, débruiter), **sans** target non plus.
:::

| Juste explorer ? | Échantillons | Modèle(s) à essayer d'abord | Si insuffisant |
|---|---|---|---|
| Oui | <10K | [[P:PCA(svd_solver='randomized')\|PCA\|ml-pca]] | [[NP:Isomap\|Isomap]] / [[NP:SpectralEmbedding\|Plongement spectral]] → [[NP:LocallyLinearEmbedding\|LLE]] |
| Oui | ≥10K | [[P:Nystroem\|Approximation de kernel]] | \- |
| Non | \- | \- | cas difficile — pas de recommandation directe |

| Pour quoi faire ? | Essayer d'abord | Si insuffisant |
|---|---|---|
| Réduire avant un autre modèle | [[P:PCA\|PCA\|ml-pca]] | [[NP:KernelPCA\|Kernel PCA]] (structure non linéaire) |
| Données creuses (comptages de mots, notes) | [[P:TruncatedSVD]] | [[P:NMF]] |
| Visualiser en 2D | [[P:PCA\|PCA\|ml-pca]] | [[NP:TSNE\|t-SNE\|ml-tsne-umap]], [[NP:UMAP\|UMAP\|ml-tsne-umap]] |

> [!TIP]
> **Cas spécifique texte** : LDA (topic modeling) est une forme de "clustering" de documents par thème sur données textuelles — hors du radar sklearn générique ci-dessus, cf. [LDA](#ml-nlp-lda).

---

:::category Détection d'anomalies {#cat-anomalies}
repérer ce qui ne ressemble pas au reste : fraude, panne, intrusion.
:::

| Situation | Essayer d'abord | Alternative |
|---|---|---|
| Pas d'étiquettes, cas général | [[NP:IsolationForest\|Isolation Forest\|ml-anomaly-detection]] | [[NP:LocalOutlierFactor\|Local Outlier Factor\|ml-anomaly-detection]] (densité locale) |
| Un jeu « normal » pour apprendre, puis juger le nouveau | [[NP:IsolationForest\|Isolation Forest\|ml-anomaly-detection]] | [[NP:OneClassSVM\|One-Class SVM\|ml-anomaly-detection]] |
| Assez d'exemples étiquetés | [classification déséquilibrée](#ml-balancing-concept) | \- |

---

:::category Recommandation {#cat-reco}
proposer à un utilisateur des articles qu'il n'a pas encore vus.
:::

| Données disponibles | Essayer d'abord | Si insuffisant |
|---|---|---|
| Attributs des articles, peu ou pas d'interactions | [[NP:NearestNeighbors\|Plus proches voisins\|ml-recommender-systems]] sur les attributs ([contenu](#ml-recommender-systems), similarité cosinus) | [approche hybride](#ml-recommender-systems) |
| Notes ou clics des utilisateurs | [[NP:NearestNeighbors\|Plus proches voisins\|ml-recommender-systems]] sur les notes ([filtrage collaboratif](#ml-recommender-systems)) | [[P:ALS\|Factorisation de matrice\|ml-recommender-systems]] (Spark MLlib, ou SVD des bibliothèques de recommandation) |
| Les deux | [approche hybride](#ml-recommender-systems) | \- |

---

:::category Séries temporelles {#cat-ts}
prévoir la suite d'une série à partir de son passé.
:::

| Situation | Essayer d'abord | À faire avant |
|---|---|---|
| Sans saisonnalité | [[P:ARIMA\|ARIMA\|ml-ts-arima]] (AR, MA et ARMA en sont des cas particuliers, [AR & MA](#ml-ts-ar-ma)) | [stationnarité](#ml-ts-stationarity), [ACF et PACF](#ml-ts-autocorrelation) |
| Saisonnalité | [[P:SARIMAX\|SARIMA\|ml-ts-arima]] | [décomposition](#ml-ts-decomposition) |
| Variables externes (prix, météo, promotions) | [[P:SARIMAX\|SARIMAX\|ml-ts-arima]] | découpage [contigu](#ml-ts-decomposition), jamais aléatoire |

---

:::compare
- {p} **Modèles paramétriques [P]** : nombre fixe de paramètres β à apprendre, indépendant de n (ex: LinearRegression, LogisticRegression, réseaux de neurones) — rapides à entraîner même sur de gros datasets (Stochastic Gradient Descent), mais nécessitent une hypothèse h a priori sur la structure des données
- {np} **Modèles non-paramétriques [NP]** : aucune hypothèse a priori — le nombre de paramètres appris dépend des données elles-mêmes (ex: KNN stocke tout le dataset, kernel-SVM calcule un noyau entre chaque paire de points) — capturent des patterns complexes automatiquement, mais plus lents et plus sujets à l'overfitting sur de gros datasets
:::
