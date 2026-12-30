---
title: Détection d'objets & segmentation
subgroup: Modèles de base
subsubgroup: CNN
---

:::compare
- **Classification** : une étiquette par image
- **Détection** : une boîte et une classe par objet
- **Segmentation sémantique** : une classe par pixel
- **Segmentation d'instances** : un masque par objet
:::

![U-Net : les traits pointillés recopient les détails d'un même niveau vers le décodeur.](../../diagrams/nn-unet.svg)

U-Net : les traits pointillés recopient les détails d'un même niveau vers le décodeur. Dessin à la manière de [The Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/) (Asimov Institute).

| Famille | Exemples | Idée |
|---|---|---|
| Détecteur en une étape | **YOLO**, SSD | boîtes et classes prédites en une passe ; rapide |
| Détecteur en deux étapes | Faster R-CNN | régions candidates, puis classement ; souvent plus lent |
| Segmentation | **U-Net** | encodeur-décodeur avec des raccourcis entre niveaux de même résolution |

![IoU de deux boîtes](../../diagrams/dl-iou.svg)

**IoU** (*intersection over union*) : surface commune entre prédiction et vérité, divisée par la surface de leur réunion. Les détecteurs se comparent en **mAP**, la précision moyenne par classe à un ou plusieurs seuils d'IoU. Les boîtes redondantes s'éliminent par *non-maximum suppression*.

> [!TIP]
> Partir d'un modèle pré-entraîné et le [fine-tuner](#dl-cnn-transfer-learning) sur ses images.

> [!WARNING]
> Vérifier la licence avant usage : les modèles YOLO d'Ultralytics, par exemple, sont sous AGPL-3.0 ([licences](#aisec-model-cards-licences)).
