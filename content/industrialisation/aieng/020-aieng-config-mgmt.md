---
title: Configuration & Versionning — Hydra, Pydantic, DVC
---

Un projet ML/LLM accumule vite des paramètres épars (hyperparamètres, chemins, clés d'API) et des fichiers trop gros pour un `git commit` classique (datasets, poids de modèle) — deux problèmes distincts, deux familles d'outils.

![Code, configuration, données](../../diagrams/ai-versioning.svg)

:::compare
- **Hydra** : framework de configuration hiérarchique (fichiers YAML composables) — surcharge des paramètres en ligne de commande (`python train.py model=resnet lr=0.01`) sans toucher au code
- **Pydantic** : valide et **type** le schéma d'une config (ou d'une réponse API) — lève une erreur explicite si un champ manque ou a le mauvais type, au lieu d'un bug silencieux détecté plus loin
:::

:::compare
- **git-lfs (Git Large File Storage)** : remplace un gros fichier par un pointeur léger **dans** le commit — le fichier réel est stocké et téléchargé à part
- **DVC (Data Version Control)** : versionne datasets **et** modèles comme du code (`dvc add`/`dvc push`, en parallèle de `git add`/`git push`), avec des pipelines reproductibles (`dvc.yaml`) qui ne ré-exécutent une étape que si son entrée a changé
:::

**Exemple** : une configuration typée. Un champ faux arrête le programme au démarrage, pas après deux heures de calcul.

```
class Entrainement(pydantic.**BaseModel**):
    modele: str
    lr: float = **Field**(gt=0, lt=1)
    epochs: int = Field(ge=1)

config = Entrainement(modele="petit", lr=3, epochs=5)   # erreur : lr doit être < 1
```

```
dvc add data/corpus.parquet      # le fichier suivi par DVC, un pointeur .dvc par git
git add data/corpus.parquet.dvc && git commit -m "Corpus"
dvc push                         # envoie les données vers le stockage distant
git checkout <commit> && dvc checkout   # retrouve code ET données de ce commit
```

> [!TIP]
> Les deux familles se combinent : une config Hydra versionnée par git détermine **quels** paramètres ont produit un modèle, DVC garantit que les données/poids correspondant à ce commit précis sont retrouvables plus tard.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Structure commune](https://github.com/xavinsky/amelioria/blob/main/docs/structure-commune.md) (une même ligne de commande et les mêmes clés de configuration, surchargées par `--set`, pour tous les exemples)
