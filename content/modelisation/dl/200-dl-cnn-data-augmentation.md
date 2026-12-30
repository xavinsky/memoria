---
title: Augmentation de données (data augmentation)
subgroup: Modèles de base
subsubgroup: CNN
---

[[P:RandomFlip]] · [[P:RandomRotation]] · [[P:RandomZoom]]

La **Data Augmentation** génère des variantes des images d'entraînement (rotation, décalage, zoom, miroir...) pour donner plus de diversité au modèle **sans** dupliquer physiquement le dataset — les variantes sont générées à la volée, batch par batch, jamais stockées en RAM.

![Une image, plusieurs versions](../../diagrams/dl-augmentation.svg)

### Le principe

1. À chaque époque, avant d'entrer dans le réseau, chaque image subit des transformations tirées au hasard.
2. L'étiquette reste la même : un chat retourné reste un chat.
3. Le réseau ne voit jamais deux fois exactement la même image.

| Transformation | À éviter quand |
|---|---|
| miroir horizontal | le sens compte (texte, panneaux) |
| miroir vertical | l'image a un haut et un bas (photos ordinaires) |
| rotation | l'angle porte l'information (chiffres 6 et 9) |
| changement de couleur | la couleur est la classe (maturité d'un fruit) |

> [!WARNING]
> La validation et le test ne s'augmentent **pas**. Les couches `Random...` le garantissent : elles sont inactives hors entraînement, `validation_split` reste donc utilisable (cf. [Early Stopping & jeu de validation](#dl-early-stopping)). Si les images sont augmentées **avant** le split, une image et sa variante peuvent se retrouver l'une en train, l'autre en validation (fuite de données).

> [!TIP]
> La Data Augmentation n'améliore pas automatiquement les performances — son effet dépend fortement de l'architecture, du learning rate et du type d'augmentation choisi ; elle peut même dégrader le résultat sur certains problèmes. À tester, pas à supposer utile par défaut.
