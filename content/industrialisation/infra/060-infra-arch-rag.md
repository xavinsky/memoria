---
title: Schéma d'infrastructure — RAG
subgroup: Architectures de référence
---

Exemple d'architecture **locale** pour du RAG — deux flux distincts partagent la même Vector Database : l'**indexation** des documents (hors ligne, en haut) et la **requête** utilisateur (à la demande, en bas).

![](../../diagrams/infra-arch-rag-1.svg)

### Les deux flux

| Étape | Indexation (hors ligne) | Requête (à la demande) |
|---|---|---|
| Entrée | documents | question de l'utilisateur |
| Transformation | découpage, embedding | embedding, recherche, reranking |
| Base vectorielle | écriture | lecture, filtrée selon les droits |
| Sortie | index à jour | réponse avec ses sources |

L'index doit suivre les documents : mises à jour, suppressions et droits d'accès.

> [!TIP]
> Le Moteur d'inférence reçoit la question + le contexte récupéré (cf. [Pipeline RAG](#aieng-rag-pipeline)) — la réponse générée revient ensuite au Client (flux retour non représenté sur le schéma).

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ RAG](https://tekio.org/exemplia/rag.html) (une réalisation exécutable, avec une partie de ces outils)
