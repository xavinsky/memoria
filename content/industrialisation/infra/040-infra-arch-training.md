---
title: Schéma d'infrastructure — Entraînement de modèle
subgroup: Architectures de référence
---

Exemple d'architecture **locale** (GPU maison) pour entraîner un modèle — les briques liées à une carte du mémo sont cliquables  ; les outils sans carte sont définis dans LexiquIA. La brique **Données (Data Lake)** (stockage brut) reste hors périmètre.

![](../../diagrams/infra-arch-training-1.svg)

### Le parcours, étape par étape

1. Les données brutes sont nettoyées et versionnées : on sait sur quoi chaque modèle a appris.
2. L'entraînement lit ces données, sur GPU ; chaque essai enregistre paramètres, métriques et modèle.
3. Une évaluation sur un jeu figé décide si le modèle est meilleur que l'actuel.
4. La version retenue entre au registre, d'où le service la charge.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Tri de tickets](https://tekio.org/exemplia/tri-tickets.html) (une réalisation exécutable, avec une partie de ces outils)
