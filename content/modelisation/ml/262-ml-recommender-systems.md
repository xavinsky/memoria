---
title: Systèmes de recommandation
subgroup: Modèles
subsubgroup: Voisins & similarité
---

[[NP:NearestNeighbors]] (scikit-learn) · [[P:ALS]] (Spark MLlib)

Deux familles : les méthodes **memory-based** (décrites ici : on précalcule des similarités entre items ou entre utilisateurs, réutilisées directement) et les méthodes **model-based**, surtout la **factorisation de matrice** (SVD, ALS), qui apprend un vecteur par utilisateur et par item à partir des seules notes observées.

:::compare
- **Content-based** : similarité calculée à partir des **attributs** des items (ex: genres/tags d'un film) — recommande des items similaires par leur contenu, même sans aucune interaction utilisateur
- **Collaborative filtering** : similarité calculée à partir des **interactions**/notes des utilisateurs (ex: matrice films × utilisateurs) — capture des similarités "de goût" invisibles dans le contenu, mais nécessite un historique d'interactions
- **Hybrid** : combine les deux (ex: moyenne des deux similarités) — plus robuste que chacune seule : le contenu ancre la recommandation dans la thématique, le collaboratif ajoute la popularité/le goût réel des utilisateurs
:::

1. Construire une matrice **item × features** (content-based : Bag-of-Words sur du texte, cf. [Vectorisation](#ml-nlp-vectorizing)) ou **item × utilisateurs** (collaborative : pivot des notes)
2. Réduire sa dimension si elle est grande/creuse (cf. [syntaxe `TruncatedSVD`](#syn-ml-recommender)) — sur du texte ou des attributs
3. Calculer la **similarité cosinus** entre un item cible et tous les autres (cf. [syntaxe de la similarité](#syn-ml-recommender)) — ou utiliser `NearestNeighbors` (cf. [NearestNeighbors](#syn-ml-nearest-neighbors)) pour ne récupérer que les k plus proches
4. Recommander les items les plus similaires (hors l'item cible lui-même)

> [!WARNING]
> **Une note manquante n'est pas un 0** : la remplir par 0 revient à dire « n'a pas aimé » et fausse les similarités. Centrer les notes par utilisateur (l'absence vaut alors « sa moyenne ») ou ne calculer que sur les notes observées.
