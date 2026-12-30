---
title: Encodage — quel encodage choisir
subgroup: Data Preparation
---

Les modèles Sklearn ne travaillent qu'avec des nombres — toute variable catégorielle doit être encodée avant `.fit()`.

:::compare
- **OrdinalEncoder** : la catégorie a un **vrai** ordre (ex: bad < average < good) — encode en un seul entier respectant cet ordre. Mauvais choix sur une variable sans ordre : crée une fausse relation numérique entre catégories (ex: Paris=0, Lyon=1, Marseille=2 n'a pas de sens).
- **OneHotEncoder** : la catégorie n'a **pas** d'ordre (ex: ville, couleur) — une colonne binaire par catégorie. Attention à la cardinalité : beaucoup de catégories distinctes → curse of dimensionality (cf. [Feature Selection](#ml-feature-selection-concept)).
- **LabelEncoder** : réservé à l'encodage de la **target** en classification — pas des features. Souvent inutile : la plupart des modèles Sklearn acceptent une target texte directement.
:::

![Ordinal et one-hot](../../diagrams/ml-encoding.svg)

> [!TIP]
> **Repère rapide** : y a-t-il un ordre naturel entre les catégories ? Oui → OrdinalEncoder. Non → OneHotEncoder (cf. [Encoding](#syn-ml-encoding), page Syntaxes, pour la syntaxe).
