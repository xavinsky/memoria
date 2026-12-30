---
title: Model cards & licences des modèles
---

Avant d'employer un modèle ou un jeu de données, deux questions : **à quoi sert-il, et avec quelles limites ?** puis **a-t-on le droit ?**

![Ce qu’il faut vérifier](../../diagrams/sec-licence.svg)

:::compare
- **Model card** : fiche d'un modèle : usage prévu et usages à éviter, données d'entraînement, métriques (par sous-population quand c'est pertinent), limites et biais connus ([article fondateur](https://arxiv.org/abs/1810.03993)). Sur Hugging Face, c'est le `README.md` du dépôt, avec la licence dans son en-tête YAML
- **Datasheet** : fiche d'un jeu de données : motivation, composition, collecte, traitements, usages recommandés ([article fondateur](https://arxiv.org/abs/1803.09010))
:::

| Licence | Usage commercial | À surveiller |
|---|---|---|
| **MIT**, **Apache 2.0** | Oui | Conserver la notice ; Apache 2.0 accorde en plus une licence de brevets |
| **CC BY-NC** | **Non** | Fréquente sur des modèles de recherche et des jeux de données |
| Licence propre à l'éditeur (ex: [Llama](https://www.llama.com/llama4/license/)) | Sous conditions | Llama 4 : mention « Built with Llama », nom des modèles dérivés commençant par « Llama », accord à demander au-delà de 700 millions d'utilisateurs actifs par mois, politique d'usage |

> [!WARNING]
> **Poids ouverts ≠ open source** : des poids téléchargeables ne donnent ni tous les droits d'usage, ni les données et le code d'entraînement. La [définition de l'IA open source](https://opensource.org/ai/open-source-ai-definition) de l'OSI demande les poids, le code et une information suffisante sur les données.

> [!TIP]
> Vérifier la licence du **modèle de base**, de ses dérivés (un modèle réglé garde les contraintes de sa base) et des **données**. L'[AI Act](#aisec-ai-act-rgpd) ajoute ses propres obligations de documentation.
