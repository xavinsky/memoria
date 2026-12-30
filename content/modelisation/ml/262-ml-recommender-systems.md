---
title: Systèmes de recommandation
subgroup: Modèles
subsubgroup: Voisins & similarité
notations: true
---

[[NP:NearestNeighbors]] (scikit-learn) · [[P:ALS]] (Spark MLlib)

Proposer à une personne des articles, films ou produits qui devraient lui plaire.

:::compare
- **Content-based** : similarité entre les **attributs** des articles (genres, mots) ; fonctionne sans aucun historique
- **Collaborative filtering** : similarité entre les **notes** ou les usages ; trouve des affinités invisibles dans le contenu, mais demande un historique
- **Hybride** : combine les deux
:::

![Filtrage collaboratif](../../diagrams/ml-recommender.svg)

### La similarité cosinus

```math
cos(a,b) = \frac{a \cdot b}{\lVert a \rVert\, \lVert b \rVert} = \frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2}\sqrt{\sum_i b_i^2}}
```

Elle compare la **direction** de deux vecteurs : 1 pour identiques à un facteur près, 0 sans rapport, −1 opposés.

### Exemple

Sur le tableau du schéma, on retire à chaque note la moyenne de la personne, puis on compare deux films sur les seules
personnes qui ont noté les deux. Le résultat : $cos(A, B) \approx 0{,}47$ et $cos(A, C) \approx -0{,}89$. B se
recommande à qui aime A, pas C.

### L'algorithme

1. Construire le tableau articles × attributs (contenu, cf. [Vectorisation](#ml-nlp-vectorizing)) ou articles ×
   personnes (collaboratif).
2. S'il est grand et vide, le réduire ([`TruncatedSVD`](#syn-ml-recommender)).
3. Calculer la similarité de l'article visé avec tous les autres ([`NearestNeighbors`](#syn-ml-nearest-neighbors)).
4. Proposer les plus proches.

### La factorisation de matrice

Les méthodes *model-based* (SVD, **ALS**) apprennent un vecteur $u_i$ par personne et $v_j$ par article, tels que la note
soit leur produit scalaire :

```math
\min_{u,v} \sum_{(i,j)\ \text{notés}} (r_{ij} - u_i^\top v_j)^2 + \alpha\big(\lVert u_i \rVert^2 + \lVert v_j \rVert^2\big)
```

**ALS** fixe les $v$ et résout les $u$, puis l'inverse : chaque moitié est une [régression Ridge](#math-ml-regularisation).

> [!WARNING]
> **Une note absente n'est pas un 0** : la remplir par 0 revient à dire « n'a pas aimé ».
