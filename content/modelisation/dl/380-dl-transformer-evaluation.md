---
title: Évaluer un LLM — BLEU, ROUGE, Perplexité
subgroup: LLM
subsubgroup: Transformers
notations: true
---

Les métriques de classification classiques (Accuracy, Precision, Recall, F1 — cf. [Métriques de classification](#ml-metrics-classification)) restent valables quand un LLM sert à **classifier**. Pour des tâches Seq2Seq (traduction, résumé), il faut d'autres métriques : il existe souvent plusieurs bonnes réponses différentes, pas **une** seule vérité terrain.

:::compare
- **BLEU** : proportion des n-grammes du texte généré qui apparaissent dans la référence (proche d'une precision), pénalise les textes trop courts — utilisé en traduction
- **ROUGE** : proportion de l'information de la référence retrouvée dans le texte généré (proche d'un recall) — utilisé en résumé
- **Perplexité** : mesure à quel point le modèle est "surpris" par un texte, à partir de la probabilité qu'il assigne à chaque token suivant (plus c'est bas, mieux c'est) — utilisée surtout pendant l'entraînement
:::

```math
\text{Perplexité} = \exp\Big(-\dfrac1N\sum_{i=1}^N \log p(w_i \mid w_{<i})\Big)
```

$w_i$ est le token numéro $i$ et $w_{<i}$ ceux qui le précèdent.

**Exemple** : quatre tokens auxquels le modèle donne les probabilités 0,5 ; 0,25 ; 0,5 ; 0,25. La perplexité vaut
2,83 : le modèle hésite comme entre presque trois choix équiprobables.

C'est l'exponentielle de la [log-loss](#ml-log-loss) moyenne par token.

> [!TIP]
> Pour des tâches ouvertes (génération libre), on complète souvent par de l'évaluation humaine (fluidité, pertinence, cohérence) ou du **LLM-as-a-judge** (un autre LLM évalue la sortie).
