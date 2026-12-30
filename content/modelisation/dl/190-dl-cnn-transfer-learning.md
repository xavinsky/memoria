---
title: Architecture typique & transfert d'apprentissage (transfer learning)
subgroup: Modèles de base
subsubgroup: CNN
---

:::compare
- **Premières couches de convolution** : capturent des motifs locaux et généraux (contours, textures) — peu de filtres (32, 64...)
- **Dernières couches de convolution** : voient une zone plus large de l'image (champ récepteur) et capturent des motifs plus globaux et abstraits (parties d'objets) — plus de filtres (128, 256...)
:::

![On réutilise les convolutions et on remplace la tête de classification.](../../diagrams/nn-transfert.svg)

On réutilise les convolutions et on remplace la tête de classification. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

Ré-entraîner depuis zéro un réseau au niveau des architectures de référence (ResNet, EfficientNet, ConvNeXt, Vision Transformer) est coûteux en temps de calcul et demande énormément de données. Le **Transfer Learning** réutilise à la place les couches de convolution d'un modèle déjà entraîné sur un très grand dataset d'images (ex: ImageNet) — ces couches savent déjà extraire des patterns visuels génériques.

1. Charger un modèle pré-entraîné (ex: EfficientNet, ResNet50) et **freezer** (geler) ses couches de convolution — leurs poids ne sont plus mis à jour pendant `model.fit()`
2. Retirer ses couches Dense d'origine (entraînées pour **sa** tâche de classification)
3. Ajouter de nouvelles couches Dense adaptées à la tâche courante
4. N'entraîner (forward/backward propagation) **que** ces nouvelles couches Dense
5. **Fine-tuning** : dégeler ensuite les dernières couches de convolution et poursuivre avec un **learning rate faible** (les couches BatchNormalization restent en mode inférence)

> [!TIP]
> **ResNet** doit sa profondeur aux **connexions résiduelles** : chaque bloc ajoute son entrée à sa sortie ($y = x + F(x)$), ce qui laisse passer le gradient. Les [Transformers](#dl-transformer-architecture) reprennent le même principe.

![Un bloc résiduel](../../diagrams/dl-residual.svg)

La dérivée de $y = x + F(x)$ vaut $1 + F'(x)$ : le terme 1 garde le gradient intact à travers des dizaines de couches,
même quand $F'(x)$ est presque nul.

> [!TIP]
> Plusieurs modèles pré-entraînés sont disponibles directement dans Keras (`keras.applications` — ResNet50, EfficientNet, ConvNeXt, VGG16...), avec leurs poids ImageNet.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Fine-tuning supervisé](https://tekio.org/amelioria/fine-tuning-supervise.html) (dont un Vision Transformer)
